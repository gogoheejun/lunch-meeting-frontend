<template>
    <div class="page">
      <div class="form-container">
        <h1>✨ 새 모임 만들기</h1>
  
        <form @submit.prevent="createMeeting">
          <label>모임 제목</label>
          <input v-model="form.title" type="text" required placeholder="ex) 점심 같이 먹을 분~" />
  
          <label>모임 장소</label>
          <input v-model="form.meetingPlace" type="text" required placeholder="ex) 삼성역 근처" />
  
          <label>식당 이름</label>
          <input v-model="form.restaurantName" type="text" placeholder="ex) 백리향" />
  
          <div class="row">
            <div>
              <label>시작 시간</label>
              <input v-model="form.startTime" type="datetime-local" required />
            </div>
            <div>
              <label>종료 시간</label>
              <input v-model="form.endTime" type="datetime-local" required />
            </div>
          </div>
  
          <label>최대 인원</label>
          <input v-model="form.maxParticipantsCount" type="number" min="2" placeholder="ex) 4" />
  
          <div class="button-row">
            <button type="button" class="cancel-btn" @click="navigateTo('/')">취소</button>
            <button type="submit" class="submit-btn">생성하기</button>
          </div>
        </form>
      </div>
    </div>
  </template>
  
  <script setup lang="ts">
  import { ref } from 'vue'
  
  const form = ref({
    title: '',
    meetingPlace: '',
    restaurantName: '',
    startTime: '',
    endTime: '',
    maxParticipantsCount: 4,
  })
  
  const createMeeting = async () => {
    try {
      const res = await fetch('http://localhost:8080/api/meeting/createMeeting', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(form.value),
      })
      const data = await res.json()
      if (data.success) {
        alert('모임이 성공적으로 생성되었습니다 🎉')
        navigateTo('/')
      } else {
        alert('모임 생성 실패: ' + data.message)
      }
    } catch (e) {
      console.error(e)
      alert('서버 오류가 발생했습니다.')
    }
  }
  </script>
  
  <style scoped>
  .page {
    background: #f7f9fc;
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: 'Noto Sans KR', sans-serif;
  }
  
  .form-container {
    background: white;
    width: 400px;
    padding: 30px 40px;
    border-radius: 16px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  }
  
  h1 {
    text-align: center;
    margin-bottom: 25px;
    color: #333;
  }
  
  form label {
    display: block;
    margin-bottom: 6px;
    font-weight: 500;
    color: #444;
  }
  
  form input {
    width: 100%;
    padding: 10px 12px;
    border: 1px solid #ccc;
    border-radius: 8px;
    margin-bottom: 16px;
    font-size: 14px;
    box-sizing: border-box;
  }
  
  /* ✅ 수정된 부분 */
  .row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    align-items: end;
  }
  
  .row > div {
    display: flex;
    flex-direction: column;
    flex: 1;
    min-width: 0;
  }
  
  .button-row {
    display: flex;
    justify-content: space-between;
    margin-top: 10px;
  }
  
  .cancel-btn {
    background: #e5e7eb;
    color: #333;
    border: none;
    padding: 10px 18px;
    border-radius: 8px;
    cursor: pointer;
  }
  
  .cancel-btn:hover {
    background: #d1d5db;
  }
  
  .submit-btn {
    background: #3b82f6;
    color: white;
    border: none;
    padding: 10px 18px;
    border-radius: 8px;
    cursor: pointer;
  }
  
  .submit-btn:hover {
    background: #2563eb;
  }
  </style>
  