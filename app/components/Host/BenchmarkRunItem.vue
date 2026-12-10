<template>
  <div class="run">
    <div class="run-row" :class="{ open: expanded, clickable: hasDetail }" @click="toggle">
      <span class="run-pill" :class="pillClass">{{ statusLabel }}</span>
      <span class="run-time" :title="absoluteTime(run.createdAt)">{{ relativeTime(run.createdAt) }}</span>

      <span v-if="check" class="run-badge" :class="{ ok: check.ok, bad: !check.ok }">{{ check.label }}</span>
      <span v-if="validMetricCount" class="run-badge">{{ validMetricCount }} metrics</span>
      <span v-if="run.operations?.length" class="run-badge">
        {{ run.operations.length }} op{{ run.operations.length === 1 ? "" : "s" }}
      </span>

      <span class="run-sp"></span>
      <span v-if="hasDetail" class="run-chev">{{ expanded ? "▾" : "▸" }}</span>
      <span v-else class="run-muted">no results yet…</span>
    </div>

    <div v-if="expanded && hasDetail" class="run-det">
      <template v-if="run.metrics.length">
        <div class="det-head">Metrics</div>
        <div class="det-kv">
          <template v-for="(m, i) in run.metrics" :key="m.metricKey + m.instance + i">
            <span :class="{ superseded: !m.isValid }">
              {{ m.metricKey }}<template v-if="m.instance"> · {{ m.instance }}</template>
            </span>
            <span :class="{ superseded: !m.isValid }">
              {{ formatMetricValue(m.value) }}<template v-if="!m.isValid"> (superseded)</template>
            </span>
          </template>
        </div>
      </template>

      <template v-if="run.deviceChecks?.length">
        <div class="det-head">GPU check</div>
        <div class="det-kv">
          <template v-for="(c, i) in run.deviceChecks" :key="c.gpuUUID + i">
            <span>{{ c.gpuType }} · {{ shortUUID(c.gpuUUID) }}</span>
            <span :class="c.verified ? 'ok' : 'bad'">{{ checkText(c) }}</span>
          </template>
        </div>
      </template>

      <template v-if="run.rawResults">
        <div class="det-head">Raw output</div>
        <a class="raw-toggle" @click="showRaw = !showRaw">
          {{ showRaw ? "▾ hide raw JSON" : "▸ view raw JSON" }}
        </a>
        <pre v-if="showRaw" class="run-raw">{{ rawJson }}</pre>
      </template>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from "vue";
import {
  relativeTime,
  absoluteTime,
  formatMetricValue,
  shortUUID,
  deviceCheckSummary,
  checkDurationSeconds,
  type BenchmarkRun,
  type DeviceCheck,
} from "~/composables/useRecentBenchmarks";

const props = defineProps<{ run: BenchmarkRun }>();

const expanded = ref(false);
const showRaw = ref(false);

const hasDetail = computed(
  () =>
    props.run.metrics.length > 0 ||
    (props.run.deviceChecks?.length ?? 0) > 0 ||
    props.run.rawResults != null
);

const validMetricCount = computed(() => props.run.metrics.filter((m) => m.isValid).length);
const check = computed(() => deviceCheckSummary(props.run.deviceChecks));

const statusLabel = computed(() => {
  const s = props.run.status || "";
  return s ? s.charAt(0).toUpperCase() + s.slice(1) : "Unknown";
});
const pillClass = computed(() => {
  const s = (props.run.status || "").toLowerCase();
  if (s === "submitted") return "sub";
  if (s === "pending") return "pend";
  return "other";
});

const rawJson = computed(() => {
  try {
    return JSON.stringify(props.run.rawResults, null, 2);
  } catch {
    return "Unable to render raw output.";
  }
});

function checkText(c: DeviceCheck): string {
  const base = c.verified ? "✓ verified" : "✗ not verified";
  const seconds = checkDurationSeconds(c.issuedAt, c.answeredAt);
  return seconds === null ? base : `${base} · ${seconds.toFixed(1)}s`;
}

function toggle() {
  if (hasDetail.value) expanded.value = !expanded.value;
}
</script>

<style lang="scss" scoped>
@use "sass:color";

.run {
  margin-bottom: 8px;
}
.run-row {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 14px;
  border: 1px solid $border-soft;
  border-radius: 10px;
  font-size: 0.82rem;
  background: $white;
  transition: background-color 0.15s ease, border-color 0.15s ease;
}
.run-row.clickable {
  cursor: pointer;

  &:hover {
    background: $surface-hover;
    border-color: $border-strong;
  }
}
.run-row.open {
  border-radius: 10px 10px 0 0;
}
.run-pill {
  font-family: $title-family;
  font-size: 0.7rem;
  font-weight: 600;
  padding: 3px 10px;
  border-radius: 999px;
  letter-spacing: 0.02em;
}
.run-pill.sub {
  background: rgba($success, 0.14);
  color: color.adjust($success, $lightness: -16%);
}
.run-pill.pend {
  background: rgba($warning, 0.18);
  color: color.adjust($warning, $lightness: -24%);
}
.run-pill.other {
  background: rgba($status-neutral, 0.16);
  color: $text-muted;
}
.run-time {
  font-weight: 600;
}
.run-badge {
  font-size: 0.68rem;
  border: 1px solid $border-soft;
  border-radius: 6px;
  padding: 1px 7px;
  color: $grey-dark;
}
.run-badge.ok {
  border-color: rgba($success, 0.35);
  background: rgba($success, 0.08);
  color: $secondary-text;
}
.run-badge.bad {
  border-color: rgba($danger, 0.35);
  background: rgba($danger, 0.06);
  color: $danger;
}
.run-sp {
  flex: 1;
}
.run-chev,
.run-muted {
  color: $text-muted;
}
.run-det {
  border: 1px solid $border-soft;
  border-top: none;
  border-radius: 0 0 10px 10px;
  background: $surface-sunken;
  padding: 12px 14px;
  font-size: 0.78rem;
}
.det-head {
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  font-size: 0.66rem;
  color: $text-muted;
  margin: 10px 0 4px;
}
.det-head:first-child {
  margin-top: 0;
}
.det-kv {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 3px 16px;
  max-width: 560px;
}
.det-kv .ok {
  color: $secondary-text;
}
.det-kv .bad {
  color: $danger;
}
.superseded {
  color: $grey-light;
  text-decoration: line-through;
}
.raw-toggle {
  font-size: 0.68rem;
  color: $secondary-text;
  cursor: pointer;
}
.run-raw {
  font-family: ui-monospace, Menlo, monospace;
  font-size: 0.7rem;
  background: $code-surface;
  color: #8ae234;
  border: 1px solid $code-surface-border;
  border-radius: 10px;
  padding: 10px;
  overflow: auto;
  margin-top: 6px;
  max-height: 320px;
}

html.dark-mode {
  .run-row {
    background: $black-ter;
    border-color: rgba($white, 0.1);
  }
  .run-row.clickable:hover {
    background: rgba($white, 0.04);
    border-color: rgba($white, 0.18);
  }
  .run-det {
    background: rgba($white, 0.03);
    border-color: rgba($white, 0.1);
  }
  .run-badge {
    color: $grey-lighter;
    border-color: rgba($white, 0.14);
  }
  .run-pill.sub,
  .run-badge.ok,
  .det-kv .ok,
  .raw-toggle {
    color: $success;
  }
  .run-pill.pend {
    color: $warning;
  }
  .superseded {
    color: $grey;
  }
}
</style>
