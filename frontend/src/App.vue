<template>
  <div class="flex flex-col h-screen justify-between p-4 max-w-md mx-auto">
    <div class="text-center font-bold text-2xl text-blue-600 mb-4">💬 Live Chat</div>
    <div class="flex-1 overflow-y-auto mb-4 space-y-2" ref="messageContainer">
      <div
        v-for="(msg, index) in messages"
        :key="index"
        class="p-3 rounded-lg shadow bg-gray-100 w-fit max-w-[70%]"
        :class="msg.user === username ? 'ml-auto bg-blue-100' : 'mr-auto bg-green-100'"
      >
        <p class="text-sm text-gray-500">{{ msg.user }}</p>
        <p>{{ msg.text }}</p>
      </div>
    </div>
    <form @submit.prevent="sendMessage" class="flex gap-2">
      <input
        v-model="message"
        type="text"
        placeholder="Type your message..."
        class="flex-1 p-2 border rounded-lg"
        required
      />
      <button type="submit" class="bg-blue-500 text-white px-4 py-2 rounded-lg">Send</button>
    </form>
  </div>
</template>

<script setup>
import { ref, onMounted, nextTick } from "vue";
import { io } from "socket.io-client";

const socket = io("http://localhost:3000");

const username = prompt("Enter your name") || "Guest";
const message = ref("");
const messages = ref([]);
const messageContainer = ref(null);

onMounted(() => {
  socket.on("receiveMessage", (data) => {
    messages.value.push(data);
    scrollToBottom();
  });
});

const sendMessage = () => {
  if (!message.value) return;
  const msg = { text: message.value, user: username };
  socket.emit("sendMessage", msg);
  message.value = "";
};

const scrollToBottom = () => {
  nextTick(() => {
    if (messageContainer.value) {
      messageContainer.value.scrollTop = messageContainer.value.scrollHeight;
    }
  });
};
</script>
