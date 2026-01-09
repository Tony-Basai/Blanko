<script setup>
import { ref } from 'vue'

import LandingPagesCard from './LandingPagesCard.vue'
import LandingImage1 from '../assets/LandingImage1.png'
import LandingImage2 from '../assets/LandingImage2.png'
import LandingImage3 from '../assets/LandingImage3.png'
import LandingImage4 from '../assets/LandingImage4.png'

const cards = ref([
    {
        id: 1,
        image: LandingImage1,
        title: "Landing one"
    },
    {
        id: 2,
        image: LandingImage2,
        title: "Landing two"
    },
    {
        id: 3,
        image: LandingImage3,
        title: "Landing three"
    },
    {
        id: 4,
        image: LandingImage4,
        title: "Landing four"
    },
])
</script>

<template>
    <section class="landing-pages" id="landing-pages">
        <div class="landing-pages__container">
            <h3 class="landing-pages__container__title">Landing pages</h3>
            <div class="landing-pages__container__cards">
                <LandingPagesCard
                    v-for="card in cards" :key="card.id"
                    :image="card.image"
                    :title="card.title"
                />
            </div>
        </div>
    </section>
</template>

<style scoped lang="scss">
.landing-pages{
    max-width: 80rem;
    width: 100%;
    margin: 0 auto;
    padding: 0 3rem 5.625rem;

    &__container{
        display: flex;
        flex-direction: column;
        gap: 1.5625rem;

        &__title{
            font-weight: 700;
            font-size: 2.5rem;
            line-height: 3rem;

            @media (max-width: 80rem){
                padding: 0 2rem;
            }
        }

        &__cards{
            max-width: 80rem;
            width: 100%;
            display: grid;
            justify-content: center;
            grid-template-columns: repeat(3, 1fr);
            gap: 1rem;

            @media (max-width: 80rem) {
                display: grid;
                justify-content: center;
                grid-template-columns: repeat(2, 1fr);
                gap: 1rem;
                padding: 0 2rem;                
            }

            @media (max-width: 48.75rem){
                display: grid;
                justify-content: center;
                grid-template-columns: repeat(1, 1fr);
            }
        }
    }

}
</style>