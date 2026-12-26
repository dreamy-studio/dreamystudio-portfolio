<script setup lang="ts">
import { watch } from 'vue'
import { useRoute } from 'vue-router'
import { computeRoute, inject as injectAnalytics, pageview } from '@vercel/analytics'
import { SpeedInsights } from '@vercel/speed-insights/vue'
import AppLayout from '@/components/layout/AppLayout.vue'
import CustomCursor from '@/components/ui/CustomCursor.vue'
import { isBrowser } from '@/composables/isBrowser'

// Route support by hand: the vendor Vue component watches the whole route, so
// hash-only navigation (`/#about`) would queue another pageview for `/`.
// `inject` is browser-guarded, and the watcher only runs after hydration.
injectAnalytics({ disableAutoTrack: true, framework: 'vue' })

if (isBrowser) {
  const route = useRoute()
  watch(
    () => route.path,
    () => {
      pageview({
        route: computeRoute(route.path, route.params),
        path: route.path,
      })
    },
    { immediate: true },
  )
}
</script>

<template>
  <AppLayout />
  <CustomCursor />
  <SpeedInsights />
</template>
