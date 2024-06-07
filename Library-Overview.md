## Overview

The vue-boosted library provides a set of components and composables that make developing Vue JS apps easier if you need to comply with WCAG 2.0 AA accessibility requirements or you need to use UI test automation frameworks such as [Selenium](https://www.selenium.dev/) or [Playwright](https://playwright.dev/).

Accessibility is made easier through the use of well formed HTML and aria tags. Test automation is made easier through the use of data-automation tags (Components provide names data-automation tags to be easily referenced from test scripts, for example data-automation-name='given-name' to easily target the given name HTML input). Accessibility and automation is designed into the framework right from the start and not an add on or after thought. Components are rendered in a way that makes sense to screen readers (well formed HTML, using native components where possible. For example, list or table elements instead of divs).

## Composables

### Interval timer

An interval timer with definable period and async callback function. The composable function 'useIntervalTimer' automatically starts the timer in the onMounted event and automatically stops the timer in the onUnmounted event.

The timer is a wrapper for window.setInterval and provides a clean interface for tracking of the timer handle and start / stop in component events.

```
<template>
  <div>
    Current tick value: {{ tick }}
  </div>
</template>

<script setup lang="ts">

import { ref } from 'vue';
import { useIntervalTimer } from 'vue-boosted';

const tick = ref(0);

useIntervalTimer(async () => {
  tick.value++;
  
  // Return false to stop timer, else true to continue running.
  return true;
}, 2000);
</script>
```

### darkMode

### language

### localSession

## Components

### BusyOverlay