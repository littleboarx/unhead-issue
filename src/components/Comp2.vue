<template>

</template>

<script setup lang="ts">
import {definePerson, useSchemaOrg} from "@unhead/schema-org/vue";

useSchemaOrg({
    '@context': 'https://schema.org',
    '@type': 'Place',
    name:'place1',
    description:'111'
})
</script>

<style scoped lang="less">

</style>
