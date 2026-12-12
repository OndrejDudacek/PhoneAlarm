<template>
	<main>
		<h1>Phone Alarm App</h1>
		<div>
			<button id="armButton" @click="toggleAlarm">
				{{ buttonText }}
			</button>
		</div>
	</main>
</template>

<script setup lang="ts">
	import { computed, ref, watch } from "vue";
	import { Capacitor } from "@capacitor/core";
	import { Motion } from "@capacitor/motion";
	import { CapacitorFlash as Flash } from "@capgo/capacitor-flash";
	import { KeepAwake } from "@capgo/capacitor-keep-awake";
	import { NativeAudio } from "@capacitor-community/native-audio";

	const armed = ref(false);
	const buttonText = computed(() =>
		armed.value ? "Disarm alarm 🔓" : "Arm alarm 🔒",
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

	void NativeAudio.preload({
		assetId: "alarm",
		assetPath: Capacitor.isNativePlatform() ? "public/alarm.mp3" : "/alarm.mp3",
		audioChannelNum: 1,
		isUrl: false,
	}).catch((error) => {
		console.error("Unable to preload the alarm sound.", error);
	});

	const toggleAlarm = () => {
		if (armed.value) {
			void disarmAlarm();
		} else {
			void armAlarm();
		}
	};

	const armAlarm = async () => {
		try {
			if (
				typeof DeviceMotionEvent !== "undefined" &&
				typeof (DeviceMotionEvent as any).requestPermission === "function"
			) {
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
				const acceleration = event.accelerationIncludingGravity ?? event.acceleration;
				const moveX = Math.abs(acceleration?.x ?? 0);
				const moveY = Math.abs(acceleration?.y ?? 0);
				const moveZ = Math.abs(acceleration?.z ?? 0);

				if (
					Math.sqrt(moveX * moveX + moveY * moveY + moveZ * moveZ) > 12 &&
					armed.value
				) {
					alarmTrigerred.value = true;
				}
			});

			await NativeAudio.setVolume({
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
			if (Capacitor.isNativePlatform()) {
				await Flash.switchOff();
				await KeepAwake.allowSleep();
			}
			await NativeAudio.stop({
				assetId: "alarm",
			});
			await Motion.removeAllListeners();
		} catch (error) {
			console.error("Error disarming alarm. " + error);
		}
	};

	watch(alarmTrigerred, async (status: boolean) => {
		if (status === false) return;
		if (Capacitor.isNativePlatform()) {
			try {
				const { value: flashAvailable } = await Flash.isAvailable();
				if (flashAvailable) {
					flashIntervalId = setInterval(async () => {
						try {
							await Flash.toggle();
						} catch (error) {
							console.error("Error toggling flashlight.", error);
						}
					}, 500);
				}
			} catch (error) {
				console.error("Unable to access the flashlight.", error);
			}
		}

		if (Capacitor.isNativePlatform()) {
			try {
				const { isSupported } = await KeepAwake.isSupported();
				if (isSupported) {
					await KeepAwake.keepAwake();
				}
			} catch (error) {
				console.error("Unable to keep the device awake.", error);
			}
		}

		try {
			await NativeAudio.loop({ assetId: "alarm" });
		} catch (error) {
			console.error("Unable to play the alarm sound.", error);
		}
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
