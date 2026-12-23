<script setup>
  import { ref, onMounted, watch } from "vue";

  import Table from "./components/Table.vue";
  import Graph from "./components/Graph.vue";
  import Calendar from "./components/Calendar.vue";

  const URL = ref(localStorage.getItem("URL"));

  watch(URL, (newURL) => {
    localStorage.setItem("URL", newURL);
  })

  const injections = ref();
  const tests = ref();

  const recipients = ref([]);
  const vials = ref([]);
  const focusedRecipient = ref(localStorage.getItem("recipient"))

  const activeData = ref({'uuid': [], 'date': ''});

  watch(focusedRecipient, (newRecipient) => {
    localStorage.setItem("recipient", newRecipient);
  })

  onMounted(() => {
        watch(() => injections.value, () => {
          recipients.value = Array.from( new Set( injections.value.map(a => a.recipient)));
          recipients.value.push('All');
          
          for(const vial of Array.from( new Set( injections.value.map(a => a.vial)))) {
            
            var val = {'vial': vial};

            const targetVial = injections.value.findLast((element) => element.vial == vial);
            val['ester'] = targetVial.ester;
            val['concentration'] = targetVial.concentration;
            val['time'] = timeAgo(targetVial.time);
            
            vials.value.push(val);
          }
          
          // console.log(Array.from( new Set( injections.value.map(a => a.ester) ) ))
        })
        watch(() => tests.value, () => {
          // console.log(Array.from( new Set( tests.value.map(a => a.test) ) ))
          // console.log(Array.from( new Set( tests.value.map(a => a.unit) ) ))
        })
    })

  function timeAgo(input) {
    const date = (input instanceof Date) ? input : new Date(input);
    const formatter = new Intl.RelativeTimeFormat('en');
    const ranges = {
      years: 3600 * 24 * 365,
      months: 3600 * 24 * 30,
      weeks: 3600 * 24 * 7,
      days: 3600 * 24,
      hours: 3600,
      minutes: 60,
      seconds: 1
    };
    const secondsElapsed = (date.getTime() - Date.now()) / 1000;
    for (let key in ranges) {
      if (ranges[key] < Math.abs(secondsElapsed)) {
        const delta = secondsElapsed / ranges[key];
        return formatter.format(Math.round(delta), key);
      }
    }
  }
</script>

<template>
  
  <div id="topView">
    <Graph 
      :recipient="focusedRecipient" 
      :injectionsData="injections" 
      :testsData="tests"
      @activeData="(data) => activeData = data"
      >
    </Graph>
    <div id="sideBar" class="surface">

      <div class="inputDiv">
        <input
          type="url"
          name="url"
          id="url"
          placeholder="http://localhost:3000"
          pattern="http://.*"
          size="30"
          required 
          :value="URL"
          @change="event => URL = event.target.value"/>
      </div>

      <div class="inputDiv">
        <select v-model="focusedRecipient">
          <option v-for="name in recipients" :value="name">
            {{ name }}
          </option>
        </select>
      </div>

      <h3>debug</h3>
      <div>{{ activeData }}</div>
      <div v-for="vial in vials">{{ vial }}</div>
    </div>

    
  </div>
  

  <div id="dataView">
    <Calendar 
      :recipient="focusedRecipient" 
      :injectionsData="injections" 
      :testsData="tests" 
      :activeData="activeData" 
      @activeData="(data) => activeData = data">
    </Calendar>

    <Table 
      :columns="['time', 'vial', 'ester', 'concentration', 'dose', 'site', 'recipient', 'notes']"
      :recipient="focusedRecipient" 
      :URL="URL" 
      :path="'injections'" 
      id="injectionsTable" 
      :activeData="activeData" 
      @update="callback => injections = callback" 
      @activeData="(data) => activeData = data">
    </Table>
  
    <Table 
      :columns="['time', 'test', 'unit', 'value', 'recipient', 'notes']"
      :recipient="focusedRecipient" 
      :URL="URL" :path="'tests'" 
      id="testsTable" 
      :activeData="activeData" 
      @update="callback => tests = callback" 
      @activeData="(data) => activeData = data">
    </Table>
  </div>
</template>

<style>

  #topView {
    display: flex;
    flex-direction: row;

    gap: 10px;

    #sideBar {
      width: 250px;
      font-size: 8pt;
    }
  }



  #dataView {
    width: 100%;
    height: 100%;
    overflow: hidden;

    display: flex;

    justify-content: space-between;

    gap: 10px;

    #calendar {
      flex-grow: 1;
    }

    #injectionsTable {
      flex-grow: 2;
    }
    
    #testsTable {
      flex-grow: 2;
    }
  }

  

  .inputDiv {
    padding: 2px;
  }

  input, select {
    width: 100%;
    height: 100%;
    border: none;
    border-radius: 5px;
    box-sizing: border-box;

    padding: 2px 5px 2px 5px;

    color: var(--ctp-macchiato-text);
    background-color: var(--ctp-macchiato-surface0);
  }

  input::-webkit-input-placeholder, select::-webkit-input-placeholder {
    color: var(--ctp-macchiato-subtext0);
  }

</style>
