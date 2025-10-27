<template>
  <div class="chat-futuristic">
    <!-- HEADER -->
    <app-bar />

    <!-- AREA CHAT -->
    <div class="chat-area" ref="chatArea">
      <div
        v-for="(msg, index) in messages"
        :key="index"
        :class="['msg-row', msg.sender === 'user' ? 'from-user' : 'from-bot']"
      >
        <div :class="['chat-bubble', msg.sender === 'user' ? 'user' : 'bot']">
          <p class="msg-text">{{ msg.text }}</p>
          <span class="timestamp">{{ formatTime(msg.time) }}</span>
        </div>
      </div>

      <!-- LOADING -->
      <div v-if="loading" class="msg-row from-bot">
        <div class="chat-bubble bot loading-bubble">
          <div class="typing-indicator">
            <span></span><span></span><span></span>
          </div>
          <p class="msg-text loading-text">BOT JAKUT sedang mengetik...</p>
        </div>
      </div>
    </div>

    <!-- INPUT -->
    <div class="chat-input">
      <v-text-field
        v-model="newMessage"
        placeholder="Ketik pesan di sini..."
        dense
        hide-details
        solo
        class="neon-input"
        @keyup.enter="sendMessage"
      ></v-text-field>
      <v-btn icon class="send-btn" @click="sendMessage" :disabled="loading">
        <v-icon color="#00eaff">{{ loading ? 'mdi-loading' : 'mdi-send' }}</v-icon>
      </v-btn>
    </div>
  </div>
</template>

<script>
import moment from "moment";
import "moment/locale/id";

export default {
  data() {
    return {
      messages: [
        { sender: "bot", text: "Selamat datang di Chatbot Pelayanan Publik Jakarta Utara.", time: new Date() },
        { sender: "bot", text: "Ada yang bisa saya bantu hari ini?", time: new Date() },
      ],
      conversationHistory: [], // 🧠 Simpan semua percakapan
      newMessage: "",
      loading: false,
    };
  },
  methods: {
    async sendMessage() {
      if (!this.newMessage.trim() || this.loading) return;

      const userMsg = this.newMessage.trim();
      this.newMessage = "";

      // Tambahkan ke tampilan
      this.messages.push({ sender: "user", text: userMsg, time: new Date() });
      this.conversationHistory.push({ role: "user", parts: [{ text: userMsg }] });
      this.scrollToBottom();
      this.loading = true;

      try {
        // === 🔹 KIRIM SEMUA RIWAYAT CHAT KE GEMINI ===
        const response = await fetch(
          "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=AIzaSyBX8zM_hJEWJsj9MNw8Q167vLKu_y5OVdY",
          {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({
              contents: [
                {
                  role: "user",
                  parts: [
                    {
                      text: `
                      Anda adalah 'BOT JAKUT', asisten pelayanan publik Jakarta Utara.
                      Jawablah dengan sopan, jelas, dan dalam konteks Jakarta Utara.
                      Jika pertanyaan di luar konteks, jawab:
                      "Maaf, pertanyaan anda diluar konteks pengetahuan saya di Jakarta Utara."
                      Sekarang lanjutkan percakapan berikut.
                      `,
                    },
                  ],
                },
                ...this.conversationHistory, // kirim semua konteks percakapan sebelumnya
              ],
            }),
          }
        );

        const data = await response.json();
        const botReply =
          data?.candidates?.[0]?.content?.parts?.[0]?.text ||
          "Maaf, saya tidak dapat memproses permintaan ini.";

        // Tambahkan balasan bot ke chat dan history
        this.messages.push({ sender: "bot", text: botReply, time: new Date() });
        this.conversationHistory.push({ role: "model", parts: [{ text: botReply }] });
      } catch (error) {
        console.error("Error saat memanggil Gemini API:", error);
        this.messages.push({
          sender: "bot",
          text: "Terjadi kesalahan saat menghubungi server.",
          time: new Date(),
        });
      } finally {
        this.loading = false;
        this.scrollToBottom();
      }
    },

    scrollToBottom() {
      this.$nextTick(() => {
        const area = this.$refs.chatArea;
        if (area) area.scrollTo({ top: area.scrollHeight, behavior: "smooth" });
      });
    },

    formatTime(time) {
      return moment(time).format("HH:mm");
    },
  },
  mounted() {
    this.scrollToBottom();
  },
};
</script>

<style scoped>
.chat-futuristic {
  display: flex;
  flex-direction: column;
  height: 92vh;
  background: radial-gradient(circle at top, #071427, #020616);
  color: #e0f7ff;
  font-family: "Poppins", sans-serif;
  overflow: hidden;
}

.chat-area {
  flex: 1;
  padding: 22px;
  overflow-y: auto;
  background-image: radial-gradient(circle at 10% 10%, rgba(0, 255, 255, 0.02), transparent 10%),
                    linear-gradient(180deg, rgba(0,0,0,0.03), transparent 30%);
}

.msg-row {
  display: flex;
  margin-bottom: 12px;
  width: 100%;
}
.msg-row.from-user {
  justify-content: flex-end;
}
.msg-row.from-bot {
  justify-content: flex-start;
}

.chat-bubble {
  max-width: 78%;
  min-width: 120px;
  padding: 12px 16px;
  border-radius: 14px;
  position: relative;
  backdrop-filter: blur(6px);
  box-shadow: 0 6px 18px rgba(0, 190, 255, 0.06), 0 1px 0 rgba(255,255,255,0.02) inset;
  word-wrap: break-word;
  line-height: 1.35;
}

.chat-bubble.bot {
  background: linear-gradient(180deg, rgba(0, 255, 255, 0.04), rgba(0, 255, 255, 0.02));
  border: 1px solid rgba(0, 255, 255, 0.12);
  color: #dff9ff;
  border-top-left-radius: 4px;
  text-align: left;
  box-shadow: 0 8px 24px rgba(0, 230, 255, 0.03);
}

.chat-bubble.user {
  background: linear-gradient(180deg, rgba(0, 200, 140, 0.08), rgba(0, 200, 140, 0.04));
  border: 1px solid rgba(0, 255, 170, 0.12);
  color: #dff9ff;
  border-top-right-radius: 4px;
  text-align: right;
  box-shadow: 0 8px 24px rgba(0, 255, 170, 0.03);
}

.msg-text {
  margin: 0;
  white-space: pre-wrap;
  word-break: break-word;
  font-size: 14.5px;
  color: inherit;
}

.timestamp {
  display: block;
  margin-top: 6px;
  font-size: 0.68rem;
  color: rgba(180, 230, 255, 0.6);
}

.chat-input {
  display: flex;
  align-items: center;
  padding: 12px 20px;
  background: linear-gradient(180deg, rgba(1,12,20,0.75), rgba(1,6,12,0.85));
  border-top: 1px solid rgba(0, 255, 255, 0.06);
}

.neon-input {
  flex: 1;
  background: rgba(255, 255, 255, 0.03);
  border-radius: 12px;
  margin-right: 10px;
}
.neon-input input {
  color: #dff9ff !important;
}

.send-btn {
  background: rgba(0, 255, 170, 0.07);
  border: 1px solid rgba(0, 255, 170, 0.12);
}
.send-btn:hover {
  box-shadow: 0 0 12px rgba(0, 255, 170, 0.18);
}

/* Typing indicator */
.typing-indicator {
  display: flex;
  align-items: center;
  justify-content: flex-start;
  margin-bottom: 5px;
}
.typing-indicator span {
  width: 6px;
  height: 6px;
  margin-right: 4px;
  background: rgba(0, 255, 255, 0.6);
  border-radius: 50%;
  animation: blink 1.2s infinite ease-in-out;
}
.typing-indicator span:nth-child(2) {
  animation-delay: 0.2s;
}
.typing-indicator span:nth-child(3) {
  animation-delay: 0.4s;
}
@keyframes blink {
  0%, 80%, 100% { opacity: 0.2; transform: translateY(0); }
  40% { opacity: 1; transform: translateY(-3px); }
}

.loading-bubble {
  opacity: 0.8;
}
.loading-text {
  font-size: 13px;
  color: rgba(200, 240, 255, 0.7);
}

.chat-area::-webkit-scrollbar {
  width: 8px;
}
.chat-area::-webkit-scrollbar-thumb {
  background: rgba(0, 255, 255, 0.08);
  border-radius: 6px;
}

@media (max-width: 600px) {
  .chat-bubble {
    max-width: 92%;
    font-size: 15px;
  }
}
</style>
