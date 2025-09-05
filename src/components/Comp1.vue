<template>

</template>

<script setup lang="ts">
import {definePerson, useSchemaOrg} from "@unhead/schema-org/vue";

useSchemaOrg({
    '@context': 'https://schema.org',
    '@type': 'Place',
    name:'place2',
    description:'222'
})
</script>

<style scoped lang="less">

</style>
