<script setup>
const props = defineProps({
    id: Number,
    image: String,
    title: String
})
</script>

<template>
                <div class="landing-pages__container__cards__card">
                    <img class="landing-pages__container__cards__card__landing-img" :src="props.image" alt="">
                    <h5 class="landing-pages__container__cards__card__landing-title">
                        {{ props.title }}
                    </h5>
                </div>
</template>

<style scoped lang="scss">
.landing-pages__container__cards__card{
    max-width: 22.5rem;
    width: 100%;
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
    border-radius: 0.375rem;
    border: 1px solid #00000029;

    &__landing-img{
        border-radius: 0.375rem 0.375rem 0 0;
        background-color: black;
    }

    &__landing-title{
        font-weight: 700;
        font-size: 1.25rem;
        line-height: 1.75rem;
        padding: 0 0 1.5625rem 2rem;
    }
}
</style>