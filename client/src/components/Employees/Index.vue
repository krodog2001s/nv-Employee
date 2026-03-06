<template>
  <div>
    <h2>Get all employees</h2>
    <h4>จำนวนพนักงาน: {{ employees.length }} คน</h4>
    <p><button @click="navigateTo('/employee/create')">สร้าง Employee</button></p>
    <hr>
    
    <div v-for="employee in employees" v-bind:key="employee.id">
      <p>ID: {{ employee.id }}</p>
      <p>ชื่อ-นามสกุล: {{ employee.firstname }} {{ employee.lastname }}</p>
      <p>อีเมล: {{ employee.email }}</p>
      <p>
        <button @click="navigateTo('/employee/'+employee.id)">ดูข้อมูล Employee</button>
        <button @click="navigateTo('/employee/edit/'+employee.id)">แก้ไข Employee</button>
        <button @click="deleteEmployee(employee)">ลบข้อมูล Employee</button>
      </p>
      <hr>
    </div>
  </div>
</template>

<script>
import EmployeeService from '../../services/EmployeeService'

export default {
  data() { 
    return { 
      employees: [] 
    } 
  },
  async created() { 
    this.refreshData() 
  },
  methods: {
    navigateTo(route) { 
      this.$router.push(route) 
    },
    async deleteEmployee(employee) {
      
      if (confirm("Want to delete?")) {
        try {
          await EmployeeService.delete(employee)
          this.refreshData()
        } catch (err) { 
          console.log(err) 
        }
      }
    },
    async refreshData() {
      try {
        
        this.employees = (await EmployeeService.index()).data
      } catch (err) { 
        console.log(err) 
      }
    }
  }
}
</script>