<template>
    <div class="page">
      <div class="container">
        <div class="header">
          <h1>🍽️ Lunch Expedition</h1>
          <button class="create-btn" @click="navigateTo('/create-meeting')">+ 새 모임 만들기</button>
        </div>
  
        <div v-if="meetingList.length === 0" class="empty">
          등록된 모임이 없습니다 😢
        </div>
  
        <div class="meeting-grid">
          <div
            v-for="meeting in meetingList"
            :key="meeting.id"
            class="meeting-card"
          >
            <h2>{{ meeting.title }}</h2>
            <p>📍 {{ meeting.meetingPlace }}</p>
            <p>🍽️ {{ meeting.restaurantName }}</p>
            <p class="time">⏰ {{ meeting.startTime }} ~ {{ meeting.endTime }}</p>
            <p class="participants">👥 최대 {{ meeting.maxParticipantsCount }}명</p>
          </div>
        </div>
      </div>
    </div>
  </template>
  
  <script setup lang="ts">
  import { ref, onMounted } from 'vue'
  
  interface Meeting {
    id: number
    title: string
    meetingPlace: string
    restaurantName: string
    startTime: string
    endTime: string
    maxParticipantsCount: number
  }
  
  const meetingList = ref<Meeting[]>([])
  
  // 조회 조건 DTO (예: 페이지 번호, 검색어 등)
  const requestBody = {
    page: 1,
    size: 20,
    searchTitle: '',
    startDate: '',
    endDate: '',
  }
  
  onMounted(async () => {
    try {
      const res = await fetch('http://localhost:8080/api/meeting/getMeetingList', {
        method: 'POST', // ✅ POST로 변경
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify(requestBody),
      })
  
      const data = await res.json()
      if (data.success && data.data) {
      meetingList.value = data.data.meetingList // ✅ 여기 수정
      console.log('서버 응답 성공:', data.data.meetingList)
        } else {
      console.warn('서버 응답 실패:', data)
    }
  } catch (error) {
    console.error('모임 목록 조회 실패:', error)
  }
  })
  </script>
  
  <style scoped>
  .page {
    background: #f7f9fc;
    min-height: 100vh;
    padding: 50px 20px;
    font-family: 'Noto Sans KR', sans-serif;
  }
  
  .container {
    max-width: 900px;
    margin: 0 auto;
    background: white;
    border-radius: 16px;
    padding: 30px;
    box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  }
  
  .header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 30px;
  }
  
  .header h1 {
    font-size: 28px;
    font-weight: bold;
    color: #333;
  }
  
  .create-btn {
    background: #3b82f6;
    color: white;
    border: none;
    border-radius: 8px;
    padding: 10px 16px;
    font-size: 15px;
    cursor: pointer;
    transition: 0.2s;
  }
  
  .create-btn:hover {
    background: #2563eb;
  }
  
  .empty {
    text-align: center;
    color: #888;
    padding: 50px 0;
  }
  
  .meeting-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 20px;
  }
  
  .meeting-card {
    background: #fff;
    border: 1px solid #eee;
    border-radius: 12px;
    padding: 20px;
    transition: 0.3s;
  }
  
  .meeting-card:hover {
    transform: translateY(-3px);
    box-shadow: 0 4px 12px rgba(0,0,0,0.08);
  }
  
  .meeting-card h2 {
    font-size: 18px;
    margin-bottom: 10px;
    color: #222;
  }
  
  .meeting-card p {
    margin: 4px 0;
    color: #555;
  }
  
  .time {
    font-size: 14px;
    color: #666;
    margin-top: 8px;
  }
  
  .participants {
    margin-top: 6px;
    font-size: 14px;
    color: #777;
  }
  </style>
  