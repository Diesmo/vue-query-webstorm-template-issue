<script setup lang="ts">
import {useQuery, useQueryClient} from '@tanstack/vue-query';
import {ref} from 'vue';

type CustomMail = { foobar: string, key: number, to: string, type: "ORDER" | "NEWSLETTER" }

export const useFetchSentMailsQuery = () => {
  const queryClient = useQueryClient();

  const {
    data,
    error,
    isLoading,
  } = useQuery({
    queryKey: ['fetchSentMails'],
    queryFn: (): Promise<CustomMail[]> => Promise.resolve([{foobar: 'bar', key: 1, to: "someMail1@example.de", type: 'NEWSLETTER' }]),
  });

  return { data, error, isLoading, queryClient };
};

const refMails = ref<CustomMail[]>([{ foobar: 'foo', key: 2, to: "someMail1@example.de", type: "ORDER" }])
const { data: tanstackMails } = useFetchSentMailsQuery();
</script>

<template>
  <div class="greetings">
    <div v-for="mail in refMails" :key="mail.key">
      <p>{{ mail.to }}: {{ mail.type }}</p>
      {{ mail.foobar}}
    </div>
    <div v-for="mail in tanstackMails" :key="mail.key">
      <p>{{ mail.to }}: {{ mail.type }}</p>
      {{ mail.foobar}}
    </div>
  </div>
</template>
