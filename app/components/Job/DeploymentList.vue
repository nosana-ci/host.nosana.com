<template>
  <div class="deployment-list-container" ref="containerRef" :style="{ minHeight: dynamicMinHeight }">

  <div class="table-container">
  <table class="table is-fullwidth is-striped is-hoverable mb-0" :class="{ 'is-small': small }">
    <thead>
      <tr>
        <th>Address</th>
        <th v-if="!small" class="is-hidden-touch">Host</th>
        <th>Started</th>
        <th class="is-hidden-mobile">Duration</th>
        <th v-if="!small" class="is-hidden-touch">Price</th>
        <th v-if="!small" class="is-hidden-touch">GPU</th>
        <th>Status</th>
      </tr>
    </thead>
    <tbody>
      <tr v-if="!jobs">
        <td colspan="5">Loading jobs..</td>
      </tr>
      <tr v-else-if="!jobs.length">
        <td colspan="5">No jobs</td>
      </tr>
      <tr v-for="job in jobs" v-else :key="job.address" class="clickable-row" @click="navigateToJob(job.address)">
        <td>
          <a :href="`https://explore.nosana.com/jobs/${job.address}`" target="_blank" rel="noopener noreferrer" class="address is-family-monospace" @click.stop>
            {{ job.address }}
          </a>
        </td>
        <td v-if="!small" class="is-hidden-touch">
          <div class="clickable-row-cell-content is-family-monospace address">
            <span v-if="job.node.toString() === '11111111111111111111111111111111'">Unclaimed</span>
            <span v-else>
              {{ job.node }}
            </span>
          </div>
        </td>
        <td>
          <span class="clickable-row-cell-content">
            <UseTimeAgo v-if="job.timeStart" v-slot="{ timeAgo }" :time="new Date(job.timeStart * 1000)">
              {{ timeAgo }}
            </UseTimeAgo>
            <span v-else>-</span>
          </span>
        </td>
        <td class="is-family-monospace is-hidden-mobile">
          <span class="clickable-row-cell-content">
            <span v-if="job.timeStart && job.timeEnd" class="duration-cell">
              <SecondsFormatter :seconds="job.timeEnd - job.timeStart" />
              <span v-if="job.timeout" class="max-duration">
                (Max <SecondsFormatter :seconds="job.timeout" :showSeconds="false" />)
              </span>
            </span>
            <span v-else-if="job.timeStart" class="duration-cell">
              <SecondsFormatter :seconds="Math.floor(timestamp / 1000) - job.timeStart" />
              <span v-if="job.timeout" class="max-duration">
                (Max <SecondsFormatter :seconds="job.timeout" :showSeconds="false" />)
              </span>
            </span>
            <span v-else> - </span>
          </span>
        </td>
        <td v-if="!small" class="is-hidden-touch">
          <span class="clickable-row-cell-content">
            <!-- If job is Running (1) or Queued (0), show CURRENT market price -->
            <span v-if="job.state === 1 || job.state === 0">
              <CurrentMarketPrice
                :marketAddressOrData="job.market.toString()"
                :marketsData="testgridMarkets"
                :decimalPlaces="3" />
            </span>
            <!-- If job is Completed (2) or Stopped (3), show HISTORICAL job price -->
            <span v-else>
              <JobPrice
                :job="job"
                :options="{ showPerHour: false, decimalPlaces: 3 }"
                :marketsData="testgridMarkets" />
            </span>
          </span>
        </td>
        <td v-if="!small" class="is-hidden-touch">
          <span class="clickable-row-cell-content">
            <a
              v-if="testgridMarkets.find((tgm: any) => tgm.address === job.market.toString())"
              :href="`https://explore.nosana.com/markets/${job.market.toString()}`"
              target="_blank"
              rel="noopener noreferrer"
              class="address"
            >
              {{
                testgridMarkets.find((tgm: any) => tgm.address === job.market.toString()).name
              }}
            </a>
            <a
              v-else
              :href="`https://explore.nosana.com/markets/${job.market.toString()}`"
              target="_blank"
              rel="noopener noreferrer"
              class="address is-family-monospace"
            >
              {{ job.market.toString() }}
            </a>
          </span>
        </td>
        <td>
          <div class="clickable-row-cell-content is-flex is-align-items-center">
            <JobStatus
              :status="job.state === 2 && job.jobStatus ? (job.jobStatus === 'success' ? 'SUCCESS' : 'FAILED') : job.state"
              :image-only="small"
            ></JobStatus>
          </div>
        </td>
      </tr>
    </tbody>
  </table>
  </div>
  <Pagination
    v-if="totalJobs && totalJobs > perPage"
    v-model="page"
    class="pagination is-centered mt-4"
    :total-page="Math.ceil(totalJobs / perPage)"
    :max-page="6"
  />
  <progress v-if="loadingJobs" class="progress is-small is-info my-0" max="100"></progress>
  </div>
</template>

<script setup lang="ts">
import type { Job } from '@nosana/sdk';
import { UseTimeAgo } from '@vueuse/components';
import type { PropType } from 'vue';
import { computed, nextTick } from 'vue';
import { useRouter } from 'vue-router';
import Pagination from "~/components/UI/Pagination.vue";
import JobStatus from "~/components/Job/Status.vue";
import JobPrice from "~/components/Job/Price.vue";
import CurrentMarketPrice from "~/components/Market/CurrentPrice.vue";
import SecondsFormatter from "~/components/UI/SecondsFormatter.vue";
import { useAPI } from "~/composables/useAPI";
import { useStatus } from '~/composables/useStatus';

const router = useRouter();

// Navigate to job explorer page
const navigateToJob = (jobAddress: string) => {
  window.open(`https://explore.nosana.com/jobs/${jobAddress}`, '_blank', 'noopener,noreferrer');
};

// Fetch stats data needed for CurrentMarketPrice
const { data: stats, pending: loadingStats } = useAPI('/api/stats');

// Extended job type to include additional properties
interface ExtendedJob extends Omit<Job, 'market' | 'timeout'> {
  market: any;
  address: string;
  usdRewardPerHour: number;
  jobStatus?: string;
  timeout?: number;
}

// Use global status system for consistent colors
const { getStatusClass } = useStatus();

// Get button classes for filter buttons
const getFilterButtonClass = (state: number) => {
  const statusClass = getStatusClass(state);
  // Convert status class to button class (remove 'is-' prefix and add 'is-outlined')
  return `${statusClass} is-outlined`;
};

// Fetch markets data for centralized pricing
const { data: testgridMarkets, pending: loadingTestgridMarkets } = await useAPI('/api/markets', { default: () => [] });


const timestamp = useTimestamp({ interval: 1000 });
const route = useRoute();
const isHostPage = computed(() => route.path.startsWith('/host/') || route.path === '/account/host');
const props = defineProps({
  jobs: {
    type: Array as PropType<Array<ExtendedJob>>,
    default: undefined,
  },
  states: {
    type: Array<number>,
    default: undefined
  },
  totalJobs: {
    type: Number,
    default: undefined,
  },
  title: {
    type: String,
    default: undefined,
  },
  small: {
    type: Boolean,
    default: false,
  },
  perPage: {
    type: Number,
    required: true,
  },
  loadingJobs: {
    type: Boolean,
    default: false,
  },
  select: {
    type: Boolean,
    default: false,
  },
});
const state = defineModel<number | null>('state', { default: null });
const changeState = (newState: number | null) => {
  page.value = 1;
  state.value = newState;
}
const page = defineModel<number>('page', { default: 1 })


// Dynamic height management to prevent layout shift during loading
const containerRef = ref<HTMLElement>()
const dynamicMinHeight = ref<string>('auto')

// Capture height before loading starts and maintain it during loading
watch(() => props.loadingJobs, (isLoading, wasLoading) => {
  if (!containerRef.value) return
  
  if (isLoading && !wasLoading) {
    // Loading started - capture current height
    const currentHeight = containerRef.value.offsetHeight
    if (currentHeight > 0) {
      dynamicMinHeight.value = `${currentHeight}px`
    }
  } else if (!isLoading && wasLoading) {
    // Loading finished - reset to auto after a brief delay to ensure smooth transition
    nextTick(() => {
      dynamicMinHeight.value = 'auto'
    })
  }
}, { immediate: true })
</script>

<style lang="scss" scoped>
.table {
  white-space: nowrap;

  .address {
    max-width: 150px;
  }

  &.is-small {
    white-space: normal;
  }
}

@include touch {
  .table {
    white-space: normal;
  }
}

@include until-widescreen {
  .table {
    font-size: 12px;

    .address {
      max-width: 70px;
      overflow: hidden;
      text-overflow: ellipsis;
    }
  }
}

.clickable-row {
  position: relative;
  z-index: 1;
  cursor: pointer;
  transition: background-color 0.2s ease;
  
  &:hover {
    background-color: $surface-hover;
  }
}

.clickable-row-link {
  position: relative;
  z-index: 2;
  display: block;
  
  &:hover {
    text-decoration: none;
  }
}

.clickable-row-cell-content {
  position: relative;
  z-index: 1;
}

.duration-cell {
  display: inline-flex;
  align-items: baseline;
  gap: 0.35em;
}

.max-duration {
  font-size: 0.85em;
  color: $text-muted;
  white-space: nowrap;
}

// Ensure status icons have proper colors even in small mode
:deep(.status-icon-wrap.status-tag) {
  &.is-info, &.is-info svg { color: $info !important; }
  &.is-success, &.is-success svg { color: $success !important; }
  &.is-warning, &.is-warning svg { color: $warning !important; }
  &.is-danger, &.is-danger svg { color: $danger !important; }
  &.is-dark, &.is-dark svg { color: $status-neutral !important; }
}

.dark-mode {
  :deep(.status-icon-wrap.status-tag) {
    &.is-dark, &.is-dark svg { color: $grey-light !important; }
  }
}
</style> 