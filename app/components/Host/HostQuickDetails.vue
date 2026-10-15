<template>
  <div class="mb-5">
    <header class="mb-5">
      <div class="is-flex is-align-items-center is-flex-wrap-wrap is-gap-1">
        <h1 class="host-name title mb-0" :title="nodeAddress">{{ shortAddress(nodeAddress) }}</h1>
        <button type="button" class="icon-btn" :class="{ 'is-copied': copied }" title="Copy address" @click="copyAddress">
          <svg v-if="copied" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round">
            <path d="M20 6 9 17l-5-5" />
          </svg>
          <svg v-else viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <rect x="9" y="9" width="13" height="13" rx="2" />
            <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1" />
          </svg>
        </button>
        <a :href="`https://solscan.io/account/${nodeAddress}`" target="_blank" rel="noopener noreferrer" class="icon-btn" title="View on Solscan">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M15 3h6v6M10 14 21 3M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6" />
          </svg>
        </a>
        <StatusPill v-if="showStatusPill" class="ml-2" :status="statusText" />
        <span v-else class="muted ml-2">{{ statusText }}</span>
      </div>

      <p class="meta-line muted is-flex is-align-items-center is-flex-wrap-wrap is-gap-1 mt-2">
        <span>Host API {{ hostApiStatus === '...' ? '...' : hostApiStatus.toLowerCase() }}</span>
        <span>·</span>
        <span v-if="runningJobAddress">
          Running job
          <a :href="`https://explore.nosana.com/jobs/${runningJobAddress}`" target="_blank" rel="noopener noreferrer" class="is-family-monospace">
            {{ shortAddress(runningJobAddress) }}
          </a>
        </span>
        <span v-else>{{ loadingJobs ? '...' : 'No running job' }}</span>
      </p>
    </header>

    <div class="ov-card stat-band py-5 mb-5">
      <div class="stat is-flex is-flex-direction-column px-5">
        <span class="k muted mb-2">GPU</span>
        <span class="v sm has-text-weight-semibold" :title="gpu.displayValue">{{ gpu.displayValue }}</span>
        <span class="s muted pt-2">
          <a v-if="marketAddress" :href="`https://explore.nosana.com/markets/${marketAddress}`" target="_blank" rel="noopener noreferrer" :class="{ 'is-family-monospace': !marketName }">
            {{ marketName || shortAddress(marketAddress) }}
          </a>
          <template v-else>No GPU pool</template>
        </span>
      </div>
      <div v-for="b in balances" :key="b.label" class="stat is-flex is-flex-direction-column px-5">
        <span class="k muted mb-2">{{ b.label }}</span>
        <span class="v has-text-weight-semibold is-flex is-align-items-baseline">
          {{ loadingBalances ? '...' : (b.value ?? '-') }}
          <span v-if="!loadingBalances && b.value !== null" class="u muted has-text-weight-normal ml-1">{{ b.unit }}</span>
        </span>
      </div>
    </div>

    <h2 class="title is-5 mb-3">System</h2>
    <div class="ov-card spec-list">
      <div v-for="f in specs" :key="f.key" class="spec is-flex is-flex-direction-column px-5 py-4">
        <span class="k muted">{{ f.label }}</span>
        <span class="v has-text-weight-medium">{{ f.displayValue }}</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import StatusPill from "~/components/UI/StatusPill.vue"
import { resolveMetricField } from "~/components/UI/AdaptiveMetricsGrid.vue"
import type { MetricField } from "~/components/UI/AdaptiveMetricsGrid.vue"
import { useMarkets } from "~/composables/useMarkets"
import { useAPI } from "~/composables/useAPI"

const props = defineProps<{
  nodeAddress: string
  nodeSpecs: any | null
  metrics: any | null
  jobs: any | null
  loadingJobs: boolean
  nodeInfo: any | null
  loadingNodeInfo: boolean
  nosBalance: any | null
  solBalance: number | null
  loadingBalances: boolean
}>()

const shortAddress = (a: string) => a && a.length > 12 ? `${a.slice(0, 6)}…${a.slice(-6)}` : a

const copied = ref(false)
const copyAddress = async () => {
  await navigator.clipboard.writeText(props.nodeAddress)
  copied.value = true
  setTimeout(() => (copied.value = false), 1500)
}

const balances = computed(() => [
  {
    label: 'NOS Balance',
    unit: 'NOS',
    value: typeof props.nosBalance?.uiAmount === 'number' ? props.nosBalance.uiAmount.toFixed(4) : null,
  },
  {
    label: 'SOL Balance',
    unit: 'SOL',
    value: typeof props.solBalance === 'number' ? (props.solBalance / 1e9).toFixed(4) : null,
  },
])

const runningJobAddress = computed(() => {
  const list = props.jobs?.jobs || []
  const running = list.find((j: any) => j.state === 1)
  return running ? running.address : null
})

const totalJobs = computed(() => props.jobs?.totalJobs ?? null)

const { markets, getMarkets } = useMarkets()
if (!markets.value) {
  getMarkets()
}

// Fetch markets data for market names
const { data: testgridMarkets } = useAPI('/api/markets', { default: () => [] })

const marketAddress = computed<string | null>(() => props.nodeSpecs?.marketAddress || null)
const marketName = computed<string | null>(
  () => testgridMarkets.value?.find((tgm: any) => tgm.address === marketAddress.value)?.name ?? null
)

const queueInfo = computed(() => {
  let position = -1
  const market = markets.value?.find((m) => {
    position = m.queue.findIndex((a: any) => a.toString() === props.nodeAddress)
    return position !== -1
  })
  if (market) {
    return { market, position }
  }
  return undefined
})

const isNode = computed(() => {
  return runningJobAddress.value || totalJobs.value || props.nodeSpecs?.marketAddress || queueInfo.value
})

// The node's own live self-reported state category (see the node's
// classifyState). Present only when the node API is reachable.
const nodeState = computed<string | null>(() => props.nodeInfo?.state ?? null)

// The node API returns a payload (state/info) only when reachable; on error the
// fetch resolves to null. Use that presence as the online/offline signal.
const nodeReachable = computed(() => !!(props.nodeInfo && (props.nodeInfo.state || props.nodeInfo.info)))

// Host API reachability, shown as its own field.
const hostApiStatus = computed(() => props.loadingNodeInfo ? '...' : (nodeReachable.value ? 'Online' : 'Offline'))

// Human-readable label per node self-reported state category.
const NODE_STATE_TEXT: Record<string, string> = {
  RUNNING_JOB: 'Running',
  QUEUED: 'Queued',
  JOINING_MARKET: 'Queued',
  RESTARTING: 'Restarting',
  STARTING: 'Starting',
  BENCHMARKING: 'Benchmarking',
  HEALTHCHECK: 'Health check',
  OTHER: 'Online',
}

const statusText = computed(() => {
  if (props.loadingNodeInfo || props.loadingJobs) return '...'
  if (!isNode.value) return 'Not a node'
  // Prefer the node's own live self-report when reachable — it reflects what
  // the node is actually doing even when on-chain job/queue data is stale.
  if (nodeReachable.value) {
    return (nodeState.value && NODE_STATE_TEXT[nodeState.value]) || 'Online'
  }
  // Node API unreachable — fall back to on-chain signals, else offline. A
  // detected running job takes precedence over stale queue membership.
  if (runningJobAddress.value) return 'Running'
  if (queueInfo.value) return 'Queued'
  return 'Offline'
})

const showStatusPill = computed(() => statusText.value !== '...' && statusText.value !== 'Not a node')

const metricFields: MetricField[] = [
  {
    key: 'gpu',
    label: 'GPU',
    paths: ['metrics.gpu.devices.0.name', 'nodeSpecs.gpus.0.gpu'],
  },
  {
    key: 'cpu',
    label: 'CPU',
    paths: ['metrics.cpu.cpu_model', 'metrics.cpu_model', 'nodeSpecs.cpu'],
  },
  {
    key: 'nvidiaDriver',
    label: 'NVIDIA Driver',
    paths: ['metrics.gpu.nvml_driver_version', 'metrics.nvml_version', 'nodeSpecs.nvmlVersion'],
    formatter: 'version',
  },
  {
    key: 'ram',
    label: 'RAM',
    paths: ['metrics.ram_gb', 'nodeSpecs.ram'],
    transformPaths: {
      'metrics.ram_gb': 'gbToMb',
    },
    formatter: 'mb',
  },
  {
    key: 'cudaVersion',
    label: 'CUDA Version',
    paths: ['metrics.gpu.runtime_version', 'metrics.cuda_runtime_version', 'nodeSpecs.cudaVersion'],
    formatter: 'version',
  },
  {
    key: 'diskSpace',
    label: 'Disk Space',
    paths: ['metrics.disk_gb', 'nodeSpecs.diskSpace'],
    formatter: 'gb',
  },
  {
    key: 'cliVersion',
    label: 'CLI Version',
    paths: ['metrics.node_version', 'nodeSpecs.nodeVersion'],
    formatter: 'version',
  },
  {
    key: 'systemEnv',
    label: 'System Environment',
    paths: ['metrics.system_environment', 'nodeSpecs.systemEnvironment'],
  },
  {
    key: 'country',
    label: 'Country',
    paths: ['metrics.network.country', 'metrics.country', 'nodeSpecs.country'],
    formatter: 'country',
  },
  {
    key: 'download',
    label: 'Download Speed',
    paths: ['metrics.network.download_mbps', 'metrics.download_mbps', 'nodeSpecs.avgDownload10'],
    formatter: 'mbps',
  },
]

const resolvedFields = computed(() =>
  metricFields.map((f) => resolveMetricField(f, { metrics: props.metrics, nodeSpecs: props.nodeSpecs }))
)
const gpu = computed(() => resolvedFields.value[0]!)
const specs = computed(() => resolvedFields.value.slice(1))
</script>

<style lang="scss" scoped>
@use "~/assets/styles/mixins" as *;

.muted {
  color: $text-muted;
}

.ov-card {
  @include soft-panel;
  color: $text;

  html.dark-mode & {
    color: $white;
  }
}

/* Header */
.host-name {
  font-size: 1.6rem;
  letter-spacing: -0.02em;
  line-height: 1.1;
}

.icon-btn {
  display: inline-grid;
  place-items: center;
  width: 26px;
  height: 26px;
  border-radius: $radius;
  border: 0;
  background: transparent;
  color: $text-muted;
  cursor: pointer;
  transition: background 0.15s ease, color 0.15s ease;

  svg {
    width: 14px;
    height: 14px;
  }

  &:hover {
    background: $surface-hover;
    color: $text;
  }

  &.is-copied {
    color: $secondary;
  }

  html.dark-mode &:hover {
    background: rgba($white, 0.08);
    color: $white;
  }
}

.meta-line {
  font-size: 0.82rem;
}

/* Stat band */
.stat-band {
  display: grid;
  grid-template-columns: 1.6fr repeat(2, 1fr);
}

.stat {
  position: relative;
  min-width: 0;

  & + &::before {
    content: "";
    position: absolute;
    left: 0;
    top: 1px;
    bottom: 1px;
    width: 1px;
    background: $grey-lighter;

    html.dark-mode & {
      background: rgba($white, 0.08);
    }
  }

  .k {
    font-size: 12px;
  }

  .v {
    font-family: $title-family;
    font-size: 23px;
    line-height: 1.05;
    letter-spacing: -0.02em;
    font-variant-numeric: tabular-nums;
  }

  .u {
    font-size: 13px;
    letter-spacing: 0;
  }

  .v.sm {
    font-size: $size-4;
    letter-spacing: -0.01em;
  }

  .sm,
  .s {
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .s {
    margin-top: auto;
    font-size: 12px;
  }
}

/* System specs: dividers drawn per column count */
@mixin spec-dividers($cols) {
  .spec {
    border-top: 0;
    border-left: 0;
  }
  .spec:nth-child(n + #{$cols + 1}) {
    border-top: 1px solid $border-soft;
  }
  .spec:not(:nth-child(#{$cols}n + 1)) {
    border-left: 1px solid $border-soft;
  }
}

.spec-list {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  @include spec-dividers(3);

  html.dark-mode & .spec {
    border-color: rgba($white, 0.08);
  }
}

.spec {
  gap: 3px;
  min-width: 0;

  .k {
    font-size: 12px;
  }

  .v {
    font-size: 0.9rem;
    word-break: break-word;
  }
}

@include touch {
  .stat-band {
    grid-template-columns: repeat(2, 1fr);
    row-gap: 24px;
  }

  .stat + .stat::before {
    display: none;
  }

  .spec-list {
    grid-template-columns: repeat(2, 1fr);
    @include spec-dividers(2);
  }
}

@media screen and (max-width: $tablet - 1px) {
  .stat-band {
    grid-template-columns: 1fr;
  }

  .spec-list {
    grid-template-columns: 1fr;
    @include spec-dividers(1);
  }
}
</style>
