<template>
  <div>
    <h1>แก้ไข Employee</h1>
    <form v-on:submit.prevent="editEmployee">
      <p>ชื่อ: <input type="text" v-model="employee.firstname"></p>
      <p>นามสกุล: <input type="text" v-model="employee.lastname"></p>
      <p>อีเมล: <input type="text" v-model="employee.email"></p>
      <p>รหัสผ่าน: <input type="password" v-model="employee.password" placeholder="กรอกเพื่อเปลี่ยนรหัสใหม่"></p>
      <p><button type="submit">ยืนยันการแก้ไข</button></p>
    </form>
    <hr>
    <button v-on:click="navigateTo('/employees')">กลับ</button>
  </div>
</template>

<script>
import EmployeeService from '../../services/EmployeeService'
export default {
  data() { return { employee: { name: '', lastname: '', email: '', password: '' } } },
  async created() {
    try {
      let employeeId = this.$route.params.employeeId
      this.employee = (await EmployeeService.show(employeeId)).data
    } catch (err) { console.log(err) }
  },
  methods: {
    async editEmployee() {
      try {
        await EmployeeService.put(this.employee)
        this.$router.push({ name: 'employees' })
      } catch (err) { console.log(err) }
    },
    navigateTo(route) { this.$router.push(route) }
  }
}
</script>