<script setup lang="ts">
import { onMounted, onUnmounted, ref, type UnwrapNestedRefs } from 'vue';
import { Icon } from '@iconify/vue';
import { display, type Weather } from '../composables/useWeather';

defineProps<{ weather: UnwrapNestedRefs<Weather> }>();

// The space between the temperature and the clock alternates between the
// condition with its feels-like temperature and the next sunrise or sunset.
const GLANCE_ROTATE_MS = 90 * 1000;
const showSun = ref(false);
let glanceTimer: ReturnType<typeof setInterval> | undefined;
onMounted(() => (glanceTimer = setInterval(() => (showSun.value = !showSun.value), GLANCE_ROTATE_MS)));
onUnmounted(() => clearInterval(glanceTimer));
</script>

<!-- 480×320 Raspberry Pi kiosk layout, read from across a room: nothing under 20px. -->
<template>
	<div
		class="p-1.5 w-full h-full transition-[filter] duration-[3000ms]"
		:class="weather.isNight ? 'brightness-[0.35]' : 'brightness-100'"
	>
		<div class="bg-panel rounded-2xl w-full h-full">
			<div class="flex flex-col px-4 py-2 h-full w-full">
				<!-- Current conditions -->
				<div class="flex items-center gap-2">
					<div class="flex items-center shrink-0" :title="weather.weatherLabel">
						<Icon :icon="`wi:${weather.weatherIcon}`" class="text-[96px] -my-2 text-soft animate-bounce-slow" />
						<span class="text-[88px] leading-none text-strong">{{ display(weather.currentTemp) }}°</span>
					</div>

					<div class="glance grow min-w-0 text-center text-[22px] leading-tight text-muted">
						<Transition name="glance" mode="out-in">
							<div v-if="showSun && weather.nextSunEvent" key="sun" class="flex flex-col items-center">
								<Icon :icon="`wi:${weather.nextSunEvent.kind}`" class="text-[44px] -my-1.5 text-soft" />
								<span>{{ weather.nextSunEvent.time }}</span>
							</div>
							<div v-else key="feels" class="flex flex-col items-center">
								<span class="text-soft">{{ weather.weatherLabel }}</span>
								<span v-if="weather.feelsLike !== null">Feels {{ weather.feelsLike }}°</span>
							</div>
						</Transition>
					</div>

					<div class="text-right shrink-0">
						<div class="text-[32px] leading-tight text-ink">{{ weather.clock }}</div>
						<div class="text-[24px] leading-snug">
							L {{ display(weather.dailyTempMin) }}° H {{ display(weather.dailyTempMax) }}°
						</div>
						<div class="text-[24px] leading-snug flex items-center justify-end">
							<Icon icon="wi:strong-wind" class="text-[30px] mr-1" />{{ display(weather.currentWindSpeed) }} km/h
						</div>
					</div>
				</div>

				<!-- Refresh line: empties over each 15-minute poll, turns amber with the data's age when stale -->
				<div class="flex items-center gap-2 mt-1 h-5" role="status">
					<div class="grow h-[3px] rounded-full overflow-hidden" :class="weather.isStale ? 'bg-warn' : 'bg-line'">
						<div
							v-if="!weather.isStale"
							class="h-full bg-soft origin-left"
							:style="{ transform: `scaleX(${weather.refreshRemaining})` }"
						></div>
					</div>
					<span v-if="weather.isStale" class="text-[20px] leading-none text-warn">{{ weather.updatedText }}</span>
				</div>

				<!-- Forecast slots -->
				<div class="grid grid-cols-6 gap-1.5 grow text-center">
					<div v-for="slot in weather.slots" :key="slot.hour" class="flex flex-col items-center justify-center">
						<div class="text-[20px] leading-tight">{{ slot.hour }}</div>
						<Icon :icon="`wi:${slot.icon}`" class="text-[44px] -my-1 text-soft" :aria-label="slot.label" />
						<div class="text-[30px] leading-tight text-strong">{{ slot.temp }}°</div>
						<div class="text-[20px] leading-tight text-rain">{{ slot.precipitationProbability }}%</div>
					</div>
				</div>
			</div>
		</div>
	</div>
</template>

<style scoped>
.glance span {
	overflow-wrap: break-word;
	text-wrap: balance;
}
/* A slow crossfade, so the change is noticed only by someone looking for it. */
.glance-enter-active {
	animation: glance-fade 1200ms ease-in-out both;
}
.glance-leave-active {
	animation: glance-fade 1200ms ease-in-out reverse both;
}
@keyframes glance-fade {
	from {
		opacity: 0;
	}
}
@media (prefers-reduced-motion: reduce) {
	.glance-enter-active,
	.glance-leave-active {
		animation: none;
	}
}
</style>
