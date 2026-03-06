<template>
  <div>
    <h1>สร้าง Employee</h1>
    <form v-on:submit.prevent="createEmployee">
      <p>ชื่อ: <input type="text" v-model="employee.firstnamename"></p>
      <p>นามสกุล: <input type="text" v-model="employee.lastname"></p>
      <p>อีเมล: <input type="text" v-model="employee.email"></p>
      <p>รหัสผ่าน: <input type="password" v-model="employee.password"></p>
      <p><button type="submit">สร้างพนักงาน</button></p>
    </form>
    <hr>
    <button v-on:click="navigateTo('/employees')">กลับ</button>
  </div>
</template>

<script>
import EmployeeService from '../../services/EmployeeService'

export default {
  data() {
    return {
      employee: {
        firstname : '',
        lastname: '',
        email: '',
        password: ''
      }
    }
  },
  methods: {
    async createEmployee() {
      try {
  
        await EmployeeService.post(this.employee)
        
        
        this.$router.push({
          name: 'employees'
        })
      } catch (err) {
        console.log(err)
      }
    },
    navigateTo(route) {
      this.$router.push(route)
    }
  }
}
</script>

<style scoped>

</style>