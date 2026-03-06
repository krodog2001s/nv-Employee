<template>
  <div>
    <h1>ดูข้อมูล Employee</h1>
    <p>ID: {{ employee.id }}</p>
    <p>ชื่อ-นามสกุล: {{ eemployee.firstname }} {{ employee.firstname }}</p>
    <p>อีเมล: {{ employee.email }}</p>
    <hr>
    <button v-on:click="navigateTo('/employees')">กลับ</button>
  </div>
</template>

<script>
import EmployeeService from '../../services/EmployeeService'
export default {
  data() { return { employee: {} } },
  async created() {
    try {
      let employeeId = this.$route.params.employeeId
      this.employee = (await EmployeeService.show(employeeId)).data
    } catch (err) { console.log(err) }
  },
  methods: { navigateTo(route) { this.$router.push(route) } }
}
</script>