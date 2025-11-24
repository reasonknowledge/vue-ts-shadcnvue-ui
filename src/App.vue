<script setup lang="ts">
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from '@/components/ui/select'
</script>

<template>
  <div class="min-h-screen flex justify-center items-center">
    <Select>
      <SelectTrigger>
        <SelectValue placeholder="Select a fruit" />
      </SelectTrigger>
      <SelectContent>
        <SelectItem value="apple"> Comprendre </SelectItem>
        <SelectItem value="banana"> Essayer </SelectItem>
        <SelectItem value="blueberry"> Se tromper </SelectItem>
        <SelectItem value="grapes"> Apprendre </SelectItem>
        <SelectItem value="pineapple"> Parce qu il n' y a pas de reussite sans echec ! </SelectItem>
      </SelectContent>
    </Select>
  </div>
</template>
