<template>
  <main class="main-container">

    <Tabs value="0" class="tab-container">
      <TabList>
        <Tab value="0">Agregar Set</Tab>
        <Tab value="1">Modificar Set</Tab>
      </TabList>
      <TabPanels class="panels">
        <TabPanel value="0">
          <SideBar></SideBar>
        </TabPanel>
        <TabPanel value="1">
          <CreateSet></CreateSet>
        </TabPanel>
      </TabPanels>
    </Tabs>
  </main>
</template>

<script>
import SideBar from './components/sideBar/SideBar.vue';
import CreateSet from './components/createSet/CreateSet.vue';

export default {
  name:'HomeScreen',
  data() {
    return {
      
    }
  },
  components:{
    SideBar,
    CreateSet
  }
}
</script>

<style>
@import './style.css'
</style>
