<script setup>
import { ref } from 'vue';

import OptionsCard from './OptionsCard.vue';
import SpeedImage from '../assets/SpeedImage.png';
import DesignImage from '../assets/DesignImage.png';
import ModularityImage from '../assets/ModularityImage.png';

const cards = ref ([
    {
        id: 1,
        image: SpeedImage,
        title: "Speed"
    },
    {
        id: 2,
        image: DesignImage,
        title: "Design"
    },
    {
        id: 3,
        image: ModularityImage,
        title: "Modularity"
    },
])

</script>

<template>
    <section class="options">
        <div class="options__container">
            <div class="options__container__cards">
                <OptionsCard
                    v-for="card in cards" :key="card.id"
                    :image="card.image"
                    :title="card.title"
                />
            </div>
        </div>
    </section>
</template>

<style scoped lang="scss">
.options{
    display: flex;
    justify-content: center;

    &__container{
        max-width: 90rem;
        width: 100%;
        display: flex;
        justify-content: center;
        padding: 0 5rem;

        &__cards{
            display: flex;
            justify-content: space-between;
            gap: 1rem;

            @media (max-width: 80rem){
                display: flex;
                flex-wrap: wrap;
                gap: 1rem;
            }
        }
    }
}
</style>