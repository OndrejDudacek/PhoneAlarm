<template>
	<main>
		<h1>Phone Alarm App</h1>
		<div>
			<button id="armButton" @click="armAlarm">{{ buttonText }}</button>
			<button class="openPopup">How it works</button>
		</div>
		<p>{{ message }}</p>
	</main>
</template>

<script setup lang="ts">
	import { computed, ref, watch } from "vue";
	import { Motion } from "@capacitor/motion";

	const armed = ref(false);
	const buttonText = computed(() =>
		armed.value ? "Disarm alarm 🔓" : "Arm alarm 🔒",
	);

	const bgColor = computed(() => (armed.value ? "#ff0f0f" : "#ffffff"));

	const message = ref("");

	const armAlarm = async () => {
		if (armed.value) {
			armed.value = false;
			await Motion.removeAllListeners();
			return;
		}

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

				if (moveX > 1 && moveY > 1 && moveZ > 1) {
					message.value = "ALAAAARMMMMM!!!";
				} else {
					message.value = "chill";
				}
			});
		} catch (error) {
			console.error(error);
		}
	};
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
		background-color: v-bind(bgColor);
		transition: background-color 0.5s ease;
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
