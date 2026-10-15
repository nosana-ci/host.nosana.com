<template>
  <div class="fb-report" :class="report.passed ? 'is-pass' : 'is-fail'">
    <div class="fb-top">
      <span class="fb-pill" :class="report.passed ? 'pass' : 'fail'">
        {{ report.passed ? "Passed" : "Failed" }}
      </span>
      <strong>Current Feedback Report</strong>
      <span class="fb-market">· {{ report.marketName || shortAddress(report.marketAddress) }}</span>
      <span class="fb-counts">
        {{ counts.passed }} passed · {{ counts.failed }} failed<template v-if="counts.optional"> · {{ counts.optional }} optional</template>
      </span>
      <a class="fb-toggle" @click="expanded = !expanded">
        {{ expanded ? "▾ hide rules" : "▸ show rules" }}
      </a>
    </div>

    <div v-if="expanded" class="fb-rules">
      <div v-for="(m, i) in report.metrics" :key="m.metricKey + i" class="fb-rule">
        <span class="fb-icon" :class="ruleClass(m)">{{ ruleIcon(m) }}</span>
        <span class="fb-key">{{ m.metricKey }}</span>
        <span v-if="m.measuredValue !== undefined" class="fb-measured">
          = {{ formatMetricValue(m.measuredValue) }}
        </span>
        <span class="fb-desc">{{ m.ruleDescription }}</span>
        <span v-if="m.isOptional" class="fb-optional">optional</span>
        <span v-if="!m.passed && !m.isOptional && m.failureMessage" class="fb-fail-msg">
          — {{ m.failureMessage }}
        </span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from "vue";
import {
  feedbackCounts,
  formatMetricValue,
  type FeedbackReport,
  type FeedbackMetric,
} from "~/composables/useRecentBenchmarks";

const props = defineProps<{ report: FeedbackReport }>();

const expanded = ref(false);
const counts = computed(() => feedbackCounts(props.report));

function shortAddress(a: string): string {
  if (!a) return "";
  return a.length <= 12 ? a : `${a.slice(0, 4)}…${a.slice(-4)}`;
}
function ruleIcon(m: FeedbackMetric): string {
  if (m.isOptional) return "○";
  return m.passed ? "✓" : "✗";
}
function ruleClass(m: FeedbackMetric): string {
  if (m.isOptional) return "muted";
  return m.passed ? "ok" : "bad";
}
</script>

<style lang="scss" scoped>
@use "sass:color";

.fb-report {
  border: 1px solid $border-soft;
  border-left: 4px solid $success;
  border-radius: 10px;
  padding: 12px 14px;
  background: rgba($success, 0.06);
  margin-bottom: 16px;
}
.fb-report.is-fail {
  border-left-color: $danger;
  background: rgba($danger, 0.06);
}
.fb-top {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
  font-size: 0.9rem;
}
.fb-pill {
  font-family: $title-family;
  font-size: 0.72rem;
  font-weight: 600;
  padding: 3px 10px;
  border-radius: 999px;
  letter-spacing: 0.02em;
}
.fb-pill.pass {
  background: rgba($success, 0.14);
  color: color.adjust($success, $lightness: -16%);
}
.fb-pill.fail {
  background: rgba($danger, 0.12);
  color: $danger;
}
.fb-market {
  color: $text-muted;
}
.fb-counts {
  font-size: 0.8rem;
  color: $grey-dark;
}
.fb-toggle {
  margin-left: auto;
  font-size: 0.78rem;
  color: $secondary-text;
  cursor: pointer;
}
.fb-rules {
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin-top: 10px;
  padding-top: 10px;
  border-top: 1px dashed $border-soft;
  font-size: 0.82rem;
}
.fb-rule {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 6px;
}
.fb-icon {
  font-weight: 700;
}
.fb-icon.ok {
  color: $secondary-text;
}
.fb-icon.bad {
  color: $danger;
}
.fb-icon.muted {
  color: $status-neutral;
}
.fb-key {
  font-weight: 600;
}
.fb-measured {
  color: $grey-dark;
}
.fb-desc {
  color: $text-muted;
  font-size: 0.76rem;
}
.fb-optional {
  font-size: 0.66rem;
  text-transform: uppercase;
  color: $text-muted;
  border: 1px solid $border-soft;
  border-radius: 4px;
  padding: 0 5px;
}
.fb-fail-msg {
  color: $danger;
  font-size: 0.76rem;
}

html.dark-mode {
  .fb-report,
  .fb-rules,
  .fb-optional {
    border-color: rgba($white, 0.1);
  }
  .fb-report {
    border-left-color: $success;
  }
  .fb-report.is-fail {
    border-left-color: $danger;
  }
  .fb-report strong {
    color: $white;
  }
  .fb-pill.pass,
  .fb-icon.ok,
  .fb-toggle {
    color: $success;
  }
  .fb-counts,
  .fb-measured {
    color: $grey-lighter;
  }
}
</style>
