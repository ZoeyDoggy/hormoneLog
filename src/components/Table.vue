<script setup>
    import { ref, watch, useTemplateRef, onMounted } from "vue";

    const emit = defineEmits(['update', 'activeData'])

    import { SquarePen, Save, Trash, X, Check, Syringe, TestTubeDiagonal } from '@lucide/vue';

    const props = defineProps(['URL', 'path', 'recipient', 'activeData', 'columns']);

    const result = ref([{}]);

    const rowRefs = useTemplateRef('rows');

    const postParams = ref(new URLSearchParams());
    const putParams = ref(new URLSearchParams());

    const focusRow = ref();

    const inputType = ref({
        'time': 'datetime-local',
        'concentration': 'number',
        'dose': 'number',
        'value': 'number',
    });

    pullData();

    function pullData() {
        result.value = [{}];

        fetch(`${props.URL}/${props.path}/`, {
            method: "GET",
            headers: {
                "Content-Type": "application/json",
            }
        })
        .then((response) => {
        response.json()
            .then((response) => {
                //console.log(response.message)
                result.value = response.message;
            })
        })
        .catch((error) => {
            console.error(`onRejected function called: ${error.message}`);
        })
    }

    function updatePostParams(key, value) {
        
        //convert human readable time to unix as seconds
        if (key == 'time') {
            value = new Date(value).getTime();
        }
        postParams.value.set(key, value)
    }

    function updatePutParams(key, value) {
        
        //convert human readable time to unix as seconds
        if (key == 'time') {
            value = new Date(value).getTime();
        }
        putParams.value.set(key, value)
    }

    function postObject () {

        fetch(`${props.URL}/${props.path}?${postParams.value.toString()}`, {
        method: "POST",
        headers: {
            "Content-Type": "application/json",
        }
        })
        .then((response) => {
            response.json()
                .then((response) => {
                    console.log(response.message)
                    pullData();
            })
        })

        postParams.value = new URLSearchParams();
    }

    function putObject () {

        focusRow.value = '';

        fetch(`${props.URL}/${props.path}?${putParams.value.toString()}`, {
        method: "PUT",
        headers: {
            "Content-Type": "application/json",
        }
        })
        .then((response) => {
            response.json()
                .then((response) => {
                    console.log(response.message)
                    pullData();
            })
        })

        putParams.value = new URLSearchParams();
    }

    function deleteObject () {
        focusRow.value = '';

        fetch(`${props.URL}/${props.path}?uuid=${putParams.value.get('uuid')}`, {
        method: "DELETE",
        headers: {
            "Content-Type": "application/json",
        }
        })
        .then((response) => {
            response.json()
                .then((response) => {
                    console.log(response.message)
                    pullData();
            })
        })

        putParams.value = new URLSearchParams();
    }

    function formatInput(key, data) {

        if (key == 'time') {
            var now = new Date(parseInt(data));
            now.setMinutes(now.getMinutes() - now.getTimezoneOffset());
            return now.toISOString().slice(0,16);
        } else {
            if (data == 'null') {
                return '';
            } else {
                return data;
            }
        }
    }

    function formatData(key, data) {
        if (key == 'time') {
            return new Date(data).toLocaleString("en-US", { year: 'numeric', month: '2-digit', day: 'numeric', hour: '2-digit', minute: '2-digit' })
        } else {
            return data;
        }
    }

    watch(focusRow, (newX) => {

        if (newX != '') {
            const array = result.value.find((element) => element.uuid == newX)
            for (const item in array) {

                if (item == 'time') {
                    array[item] = new Date(array[item]).getTime();
                }
                if (array[item] != 'null' && array[item] != null) {
                    putParams.value.set(item, array[item])
                }
            }
        } else {
            putParams.value = new URLSearchParams()
        }
    })

    watch(result, (newResult) => {

        emit('update', newResult);
    })

    onMounted(() => {

        columnUpdate();

        watch(() => props.recipient, (newFocus, oldFocus) => {
            columnUpdate(newFocus, oldFocus);
        });

        watch(() => props.activeData, (newFocus, oldFocus) => {

            for(const item of newFocus.uuid) {
                const element = rowRefs.value.find((element) => element.id == item.uuid);
                
                if (element) {
                    element.classList.add("focusedData");

                    element.scrollIntoView({
                        behavior: "smooth",
                        block: "center",
                        inline: "nearest"
                    });
                }
            }

            for(const item of oldFocus.uuid) {
                const uuid = rowRefs.value.find((element) => element.id == item.uuid);
                
                if (uuid) {
                    rowRefs.value.find((element) => element.id == item.uuid).classList.remove("focusedData");
                }
            }

            if(newFocus.uuid.length == 0 && oldFocus.uuid.length == 0 && newFocus.date != "") {
                console.log('test')
            }
        })
    });

    function columnUpdate() {

        if (props.recipient != 'All' && props.recipient != undefined) {
            props.columns.splice(props.columns.indexOf('recipient'), 1);
        }
    }

    function updateActiveData(row) {

        console.log(row)

        const dateString = new Date(row.time).toLocaleDateString(undefined, {year: "numeric",month: "numeric",day: "numeric",});
        console.log(dateString)

        if(props.activeData.date === dateString) {
            emit('activeData', {'uuid': [], 'date': ''})
        } else {
            emit('activeData', {'uuid': [{'uuid': row.uuid, 'type': row.ester, 'date': dateString}], 'date': dateString})
        }
    }

    function columnCollapse(item) {
        
        if(item.includes('recipient') && props.recipient != 'All') {
            return 'collapsed';
        } else {
            return '';
        }
    }
</script>

<template>
    <div class="graphDiv surface">
        <div class="titleBar">
            <Syringe v-if="props.path == 'injections'"/>
            <TestTubeDiagonal v-else/>
            <h3>{{ props.path }}</h3>
            <div>{{ putParams }}</div>
            <div>{{ postParams }}</div>
            <div>{{ props.columns }}</div>
        </div>
        
        <table>
            <thead>
                <tr>
                    <!-- <template v-for="item in Object.keys(result[0])"> -->
                    <template v-for="key in props.columns">
                        <th  v-if="key != 'uuid'" :class="`${key}Column ${columnCollapse(key)}`">{{ key }}</th>
                    </template>
                    <th :class="`buttonColumn`"></th>
                </tr>
    
                <tr>
                    <template v-for="key in props.columns">
                        <td v-if="key != 'uuid'" :class="columnCollapse(key)">
                            <div class="inputDiv"> 
                                <select v-if="['ester', 'site', 'recipient', 'vial', 'test', 'unit'].includes(key)" :value="postParams.get(key)" @change="event => updatePostParams(key, event.target.value)">
                                    <option v-for="name in Array.from( new Set( result.map(a => a[key])))" :value="name">
                                        {{ name }}
                                    </option>
                                </select>
    
                                <input v-else :type="inputType[key]" :placeholder="key" :value="postParams.get(key)" @change="event => updatePostParams(key, event.target.value)">
                            </div>
                        </td>
                    </template>
                    <td><button value="submit" @click="postObject"><Save /></button></td>
                </tr>
            </thead>
    
            <tbody>
            
                <template v-for="row in result" :key="row.uuid">
                    <tr 
                    v-if="row.recipient == props.recipient  || props.recipient.includes('All')" 
                    :id="row.uuid" 
                    ref="rows" 
                    class="hoverInteract"
                    @click="updateActiveData(row)"
                    >
                        <template v-for=" key in props.columns">
           
                            <td v-if="focusRow != row.uuid" :class="columnCollapse(key)">{{ formatData(key, row[key]) }}</td>
                            <td v-else><input :class="columnCollapse(key)" :type="inputType[key]" :placeholder="key" :value="formatInput(key, putParams.get(key))" @change="event => updatePutParams(key, event.target.value)"></td>
                        </template>
                        
                        <td v-if="focusRow != row.uuid"><button id="rowEdit" @click="focusRow = row.uuid"><SquarePen /></button></td>

                        <template v-else>
                            <td><button @click="putObject"><Save /></button></td>
                            <td><button @click="deleteObject"><Trash /></button></td>
                            <td><button @click="focusRow = ''"><X /></button></td>
                        </template>
                            
                    </tr>
                </template>
            </tbody>
        </table>
    </div>
</template>



<style scoped>

    #rowSave, #rowConfirm, #rowCancel {
        visibility: hidden;
        width: 0;
    }
    tr {
        height: 25px;
        overflow: visible;
        border-radius: 5px;
    }
    tr:nth-child(even) {
        background-color: var(--ctp-macchiato-mantle);
    }

    .graphDiv {
        overflow: scroll;
        overscroll-behavior: none;
        pointer-events: auto;


        padding-top: 0px;
    }

    table {
        width: 100%;
        table-layout: auto;
        border-collapse: collapse;

        position: relative;
    }
    td {
        height: inherit;
        position: relative;
        
    }
    td, th {
        padding: 2px 5px 2px 5px;
        font-size: 10pt;
    }
    td div {
        position: absolute;
        display: inline-block;
        top: 0;
        right: 0;
        bottom: 0;
        left: 0;
        margin: 0px;

        
    }

    /* .collapsed,
    .collapsed {
        display: none;
    } */

    button {
        height: inherit;
        aspect-ratio: 1;
        padding: 0px;
        display: flex;
        align-items: center;
        justify-content: center;
        margin: 0px;

        border: none;
        border-radius: 5px;

        color: var(--ctp-macchiato-crust);
        background-color: var(--ctp-macchiato-lavender);
    }
    .timeColumn {
        width: 160px;
    }
    .buttonColumn {
        width: 1px;
    }
    svg {
        height: 14px;
        width: 14px;
    }
    th, h3 {
        text-transform: capitalize;
    }

    thead {
        position: sticky;

        top: 0;

        background-color: var(--ctp-macchiato-crust);
        filter: drop-shadow(0px 2px 5px rgb(from var(--ctp-macchiato-crust) r g b / 100%));

        z-index: 10;
        
        

        tr {
            background-color: var(--ctp-macchiato-crust);
        }

        tr:nth-child(even) {
            background-color: var(--ctp-macchiato-crust);
        }
    }

    .titleBar {
        display: flex;
        align-items: center;
        margin: 0;

        gap: 6px;
        
        padding: 0.8em 0em .8em 0.3em;

        svg {
            width: 18px;
            height: 18px;
        }

        h3 {
            margin: 0;
        }
    }
</style>