<template>
    <div id="signUpPage" class="bg-yellow">
  <div class="container signUpPage vhContainer">
    <div class="side">
      <a href="#"><img class="logoImg" src="https://raw.githubusercontent.com/hexschool/2022-web-layout-training/main/todolist/logo.png" alt=""></a>
      <img class="d-m-n" src="https://raw.githubusercontent.com/hexschool/2022-web-layout-training/main/todolist/img.png" alt="workImg">
    </div>
    <div>
      <form class="formControls" action="index.html">
        <h2 class="formControls_txt">註冊帳號</h2>
        <label class="formControls_label" for="email">Email</label>
        <input class="formControls_input" type="text" id="email" name="email" 
          placeholder="請輸入 email" v-model="signupField.email"
          required>
          {{ signupField.email }}
        <label class="formControls_label" for="name">您的暱稱</label>
        <input class="formControls_input" type="text" name="name" id="name" 
          placeholder="請輸入您的暱稱" v-model="signupField.nickname">
        <label class="formControls_label" for="pwd">密碼</label>
        <input class="formControls_input" type="password" name="pwd" id="pwd" 
          placeholder="請輸入密碼" v-model="signupField.password"
          required>
        <label class="formControls_label" for="pwd">再次輸入密碼</label>
        <input class="formControls_input" type="password" name="pwd" id="pwd" 
          placeholder="請再次輸入密碼" v-model="signupField.confirmPassword"
          required>
        <input class="formControls_btnSubmit" type="button" 
          @click="handleRegister" value="註冊帳號">
        <router-link class="formControls_btnLink" to="/login">登入</router-link>
      </form>
    </div>
  </div>
</div>
</template>

<script setup>
import { onMounted, ref } from 'vue';
import axios from 'axios';
const api = 'https://todolist-api.hexschool.io/';
    
    const signupField = ref({
        email: 'abc123@gmail.com',
        password: '',
        nickname: 'abc123',
        confirmPassword: ''
    });

    const signupRes = ref('');
    const signup = async () => {
        try {
           const res = await axios.post(`${api}users/sign_up`, signupField.value);
            console.log('註冊結果', res);
            signupRes.value = res.data.uid;
            router.push('/login');
            }
        catch (error) {
            console.error('註冊失敗', error);
            alert('註冊失敗，請檢查輸入的資料是否正確');
        }
    };

    const signInField = ref({
        email: '',
        password: ''
    });

/*
import { ref } from 'vue';
  import { useRouter } from 'vue-router';
  import axios from 'axios';
  import { register } from '../utils/api.js'; 

  const router = useRouter();

  //表單資料
  const email = ref('');
  const nickname = ref('');
  const password = ref('');
  const confirmPassword = ref(''); 
  
  const handleRegister = async () => {
    
    try {
      // 假設有一個註冊的 API
      const response = 
      await register(email.value, password.value, nickname.value);
      alert('註冊成功，請登入');
      router.push('/login');
    } catch (error) {
      console.error(`error:${error}`);
      alert(error.response.data.message || '註冊失敗，請稍後再試');
    }
  }
*/
</script>