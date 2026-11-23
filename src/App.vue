<template>
	<main>
		<h1>Phone Alarm App</h1>
		<div>
			<button id="armButton" @click="amrDisarmFunction">
				{{ buttonText }}
			</button>
		</div>
	</main>
</template>

<script setup lang="ts">
	import { computed, ref, watch } from "vue";
	import { Motion } from "@capacitor/motion";
	import { CapacitorFlash as Flash } from "@capgo/capacitor-flash";
	import { KeepAwake } from "@capgo/capacitor-keep-awake";
	import { NativeAudio } from "@capacitor-community/native-audio";

	const armed = ref(false);
	const buttonText = computed(() =>
		armed.value ? "Disarm alarm 🔓" : "Arm alarm 🔒",
	);

	const amrDisarmFunction = computed(() =>
		armed.value ? disarmAlarm : armAlarm,
	);
	const alarmTrigerred = ref(false);

	const bgColor = computed(() => (armed.value ? "#ff0f0f" : "#ffffff"));
	watch(
		bgColor,
		(newColor) => {
			document.body.style.backgroundColor = newColor;
			document.body.style.transition = "background-color 0.5s ease";
		},
		{ immediate: true },
	);

	NativeAudio.preload({
		assetId: "alarm",
		assetPath: "public/alarm.mp3", // <-- Add "public/" here
		audioChannelNum: 1,
		isUrl: false,
	});

	const armAlarm = async () => {
		try {
			if (typeof (DeviceMotionEvent as any).requestPermission === "function") {
				const permissionState = await (
					DeviceMotionEvent as any
				).requestPermission();
				if (permissionState !== "granted") {
					console.error("Permission to access device motion was denied.");
					return;
				}
			}

			armed.value = true;

			await Motion.addListener("accel", (event) => {
				const moveX = Math.abs(event.acceleration.x);
				const moveY = Math.abs(event.acceleration.y);
				const moveZ = Math.abs(event.acceleration.z);

				if (moveX > 1 && moveY > 1 && moveZ > 1 && armed.value) {
					alarmTrigerred.value = true;
				}
			});

			NativeAudio.setVolume({
				assetId: "alarm",
				volume: 1,
			});
		} catch (error) {
			console.error("Error arming alarm. " + error);
		}
	};

	let flashIntervalId: number;
	const disarmAlarm = async () => {
		alarmTrigerred.value = false;
		armed.value = false;

		try {
			clearInterval(flashIntervalId);
			await Flash.switchOff();
			await KeepAwake.allowSleep();
			NativeAudio.stop({
				assetId: "alarm",
			});
		} catch (error) {
			console.error("Error disarming alarm. " + error);
		}
	};

	watch(alarmTrigerred, async (status: boolean) => {
		if (status === false) return;
		if (await Flash.isAvailable()) {
			flashIntervalId = setInterval(async () => {
				try {
					await Flash.toggle();
				} catch (error) {
					console.error("Error toggleing flash light. " + error);
				}
			}, 500);
		}

		if (await KeepAwake.isSupported()) {
			await KeepAwake.keepAwake();
		}

		NativeAudio.loop({
			assetId: "alarm",
		});
	});
</script>

<style>
	html,
	body,
	#app {
		width: 100vw;
		height: 100vh;
	}

	#app {
		display: flex;
		justify-content: center;
		align-items: center;
	}

	main {
		width: 60%;
		height: 100%;
		display: flex;
		flex-direction: column;
		justify-content: center;
		gap: 5%;

		div {
			display: flex;
			flex-direction: column;
			gap: 10%;
		}
	}
</style>
