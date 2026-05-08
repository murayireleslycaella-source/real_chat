<script setup>
import { ref, onMounted } from 'vue'

const dummyUsers = [
  { id: 1, name: '👨‍💻 Lesly Caella', email: 'leslycaella@gmail.com', password: '1234', online: true },
  { id: 2, name: '🎨 Isca', email: 'isca@gmail.com', password: '1234', online: true },
  { id: 3, name: '🌸 Iris Caia', email: 'iriscaia@gmail.com', password: '1234', online: false },
  { id: 4, name: '👩 Alice', email: 'alice@gmail.com', password: '1234', online: true },
  { id: 5, name: '😎 Bob', email: 'bob@gmail.com', password: '1234', online: false },
  { id: 6, name: '⚡ Sam', email: 'sam@gmail.com', password: '1234', online: true },
  { id: 7, name: '🔥 Gab', email: 'gab@gmail.com', password: '1234', online: true },
  { id: 8, name: '🧠 Issa', email: 'issa@gmail.com', password: '1234', online: false },
  { id: 9, name: '💖 Lisa', email: 'lisa@gmail.com', password: '1234', online: true },
  { id: 10, name: '🚀 Eric', email: 'eric@gmail.com', password: '1234', online: true }
]

localStorage.setItem('users', JSON.stringify(dummyUsers))

const users = ref(dummyUsers)

const user = ref(JSON.parse(localStorage.getItem('user')) || null)

const loginForm = ref({
  email: '',
  password: ''
})

function login() {
  const found = users.value.find(
    u =>
      u.email.trim().toLowerCase() === loginForm.value.email.trim().toLowerCase() &&
      u.password === loginForm.value.password
  )

  if (!found) {
    alert('Wrong email or password')
    return
  }

  user.value = found
  localStorage.setItem('user', JSON.stringify(found))
}

function logout() {
  user.value = null
  localStorage.removeItem('user')
}

const activeChat = ref(null)
const input = ref('')

const chats = ref(JSON.parse(localStorage.getItem('chats') || '{}'))

function getKey(a, b) {
  return [a, b].sort().join('-')
}

function openChat(u) {
  activeChat.value = u
}

function messages() {
  if (!activeChat.value) return []

  const key = getKey(user.value.id, activeChat.value.id)

  return chats.value[key] || []
}

function sendMessage() {
  if (!input.value.trim()) return
  if (!activeChat.value) return

  const key = getKey(user.value.id, activeChat.value.id)

  if (!chats.value[key]) {
    chats.value[key] = []
  }

  chats.value[key].push({
    id: Date.now(),
    from: user.value.id,
    text: input.value,
    time: new Date().toLocaleTimeString([], {
      hour: '2-digit',
      minute: '2-digit'
    })
  })

  localStorage.setItem('chats', JSON.stringify(chats.value))

  input.value = ''
}

function deleteMessage(id) {
  const key = getKey(user.value.id, activeChat.value.id)

  chats.value[key] = chats.value[key].filter(
    m => m.id !== id
  )

  localStorage.setItem('chats', JSON.stringify(chats.value))
}

const groups = ref(JSON.parse(localStorage.getItem('groups') || '[]'))

const groupName = ref('')

function createGroup() {
  if (!groupName.value.trim()) return

  groups.value.push({
    id: Date.now(),
    name: groupName.value
  })

  localStorage.setItem('groups', JSON.stringify(groups.value))

  groupName.value = ''
}

onMounted(() => {
  window.addEventListener('storage', () => {
    chats.value = JSON.parse(localStorage.getItem('chats') || '{}')
    groups.value = JSON.parse(localStorage.getItem('groups') || '[]')
  })
})
</script>

<template>

<div v-if="!user" class="login-page">

  <div class="login-box">

    <h1>ChatWave 💬</h1>

    <input
      v-model="loginForm.email"
      placeholder="Email"
    />

    <input
      v-model="loginForm.password"
      type="password"
      placeholder="Password"
    />

    <button @click="login">
      Login
    </button>

    <div class="demo">
      Demo Password: 1234
    </div>

  </div>

</div>

<div v-else class="app">

  <aside class="sidebar">

    <div class="top-profile">

      <img
        :src="`https://i.pravatar.cc/150?u=${user.id}`"
        class="profile-img"
      />

      <div>

        <div class="profile-name">
          {{ user.name }}
        </div>

        <div class="profile-email">
          {{ user.email }}
        </div>

      </div>

    </div>

    <div class="sidebar-title">
      Chats
    </div>

    <div
      v-for="u in users.filter(x => x.id !== user.id)"
      :key="u.id"
      class="chat-item"
      @click="openChat(u)"
    >

      <img
        :src="`https://i.pravatar.cc/150?u=${u.id}`"
        class="avatar"
      />

      <div class="chat-info">

        <div class="chat-name">
          {{ u.name }}
        </div>

        <div class="chat-status">
          {{ u.online ? 'online' : 'offline' }}
        </div>

      </div>

      <div
        class="status-dot"
        :class="u.online ? 'online' : 'offline'"
      ></div>

    </div>

    <div class="sidebar-title">
      Groups
    </div>

    <div
      v-for="g in groups"
      :key="g.id"
      class="chat-item"
    >
      👥 {{ g.name }}
    </div>

    <input
      v-model="groupName"
      placeholder="New group..."
    />

    <button @click="createGroup">
      Create Group
    </button>

    <button
      class="logout-btn"
      @click="logout"
    >
      Logout
    </button>

  </aside>

  <main class="chat-section">

    <header class="chat-header">

      <template v-if="activeChat">

        <div class="header-user">

          <img
            :src="`https://i.pravatar.cc/150?u=${activeChat.id}`"
            class="header-avatar"
          />

          <div>

            <div class="header-name">
              {{ activeChat.name }}
            </div>

            <div class="header-status">
              {{ activeChat.online ? 'online' : 'offline' }}
            </div>

          </div>

        </div>

      </template>

      <template v-else>

        Select a chat 💬

      </template>

    </header>

    <div class="messages">

      <div
        v-for="m in messages()"
        :key="m.id"
        class="message-wrapper"
        :class="{ me: m.from === user.id }"
      >

        <div
          class="message"
          :class="{ me: m.from === user.id }"
        >

          <div class="message-text">
            {{ m.text }}
          </div>

          <div class="message-bottom">

            <span class="time">
              {{ m.time }}
            </span>

            <button
              class="delete-btn"
              @click="deleteMessage(m.id)"
            >
              
            </button>

          </div>

        </div>

      </div>

    </div>

    <footer class="chat-footer">

      <input
        v-model="input"
        @keyup.enter="sendMessage"
        placeholder="Type a message"
      />

      <button @click="sendMessage">
        ➤
      </button>

    </footer>

  </main>

</div>

</template>

<style scoped>

*{
  margin:0;
  padding:0;
  box-sizing:border-box;
}

body{
  font-family:system-ui;
}

.login-page{
  height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;
  background:#0b141a;
}

.login-box{
  width:340px;
  background:#202c33;
  padding:30px;
  border-radius:20px;
  display:flex;
  flex-direction:column;
  gap:14px;
}

.login-box h1{
  color:white;
  text-align:center;
}

.login-box input{
  padding:14px;
  border:none;
  border-radius:12px;
  background:#2a3942;
  color:white;
  outline:none;
}

.login-box button{
  padding:14px;
  border:none;
  border-radius:12px;
  background:#00a884;
  color:white;
  cursor:pointer;
  font-weight:bold;
}

.demo{
  text-align:center;
  color:#94a3b8;
  font-size:13px;
}

.app{
  height:100vh;
  width:100%;
  display:flex;
  overflow:hidden;
  background:#0f172a;
  font-family:system-ui;
}

.sidebar{
  width:340px;
  min-width:340px;
  height:100vh;
  overflow-y:auto;
  background:#111827;
}

.top-profile{
  display:flex;
  align-items:center;
  gap:12px;
  padding:10px;
}

.profile-img{
  width:48px;
  height:48px;
  border-radius:50%;
}

.profile-name{
  color:white;
  font-weight:bold;
}

.profile-email{
  color:#94a3b8;
  font-size:12px;
}

.sidebar-title{
  color:#94a3b8;
  padding-left:8px;
  font-size:13px;
}

.chat-item{
  display:flex;
  align-items:center;
  gap:10px;
  padding:12px;
  border-radius:12px;
  cursor:pointer;
  transition:.2s;
}

.chat-item:hover{
  background:#2a3942;
}

.avatar{
  width:45px;
  height:45px;
  border-radius:50%;
}

.chat-info{
  display:flex;
  flex-direction:column;
}

.chat-name{
  color:white;
  font-weight:600;
}

.chat-status{
  color:#94a3b8;
  font-size:12px;
}

.status-dot{
  width:10px;
  height:10px;
  border-radius:50%;
  margin-left:auto;
}

.online{
  background:#00d757;
}

.offline{
  background:gray;
}

.sidebar input{
  padding:12px;
  border:none;
  border-radius:12px;
  background:#2a3942;
  color:white;
}

.sidebar button{
  padding:12px;
  border:none;
  border-radius:12px;
  background:#00a884;
  color:white;
  cursor:pointer;
}

.logout-btn{
  margin-top:auto;
  background:#ef4444 !important;
}

.chat-section{
  flex:1;
  height:100vh;
  display:flex;
  flex-direction:column;
  overflow:hidden;
}

.chat-header{
  height:70px;
  background:#202c33;
  display:flex;
  align-items:center;
  padding:0 20px;
  color:white;
}

.header-user{
  display:flex;
  align-items:center;
  gap:12px;
}

.header-avatar{
  width:42px;
  height:42px;
  border-radius:50%;
}

.header-name{
  font-weight:bold;
}

.header-status{
  color:#94a3b8;
  font-size:12px;
}

.messages{
  flex:1;
  overflow-y:auto;
  padding:20px;
  display:flex;
  flex-direction:column;
  gap:12px;
}

.message-wrapper{
  display:flex;
}

.message-wrapper.me{
  justify-content:flex-end;
}

.message{
  max-width:65%;
  background:#202c33;
  color:white;
  padding:10px 12px;
  border-radius:14px;
}

.message.me{
  background:#005c4b;
}

.message-bottom{
  display:flex;
  justify-content:flex-end;
  align-items:center;
  gap:8px;
  margin-top:6px;
}

.time{
  font-size:11px;
  color:#d1d5db;
}

.delete-btn{
  background:none;
  border:none;
  cursor:pointer;
}

.chat-footer{
  padding:12px;
  background:#202c33;
  display:flex;
  gap:10px;
}

.chat-footer input{
  flex:1;
  padding:14px;
  border:none;
  border-radius:12px;
  background:#2a3942;
  color:white;
  outline:none;
}

.chat-footer input::placeholder{
  color:#94a3b8;
}

.chat-footer button{
  width:55px;
  border:none;
  border-radius:12px;
  background:#00a884;
  color:white;
  cursor:pointer;
  font-size:18px;
}

</style>