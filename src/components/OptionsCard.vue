<script setup>
const props = defineProps ({
    id: Number,
    image: String,
    title: String
})

</script>

<template>
            <div class="options__cards__card">
                <img class="options__cards__card__img" :src="props.image" alt="">
                <div class="options__cards__card__info">
                    <h5 class="options__cards__card__info__title">
                        {{ props.title }}
                    </h5>
                    <p class="options__cards__card__info__description">
                        Open a commercial-grade current account from anywhere
                    </p>
                </div>
            </div>
</template>

<style scoped lang="scss">
.options__cards__card{
    max-width: 26rem;
    width: 100%;
    display: flex;
    gap: 1.5rem;

    @media (max-width: 30rem){
        display: flex;
        flex-direction: column;
        gap: 1rem;
    }

    &__img{
        max-width: 6.25rem;
        width: 100%;
    }   
    
    &__info{
        display: flex;
        flex-direction: column;
        gap: 0.8125rem;
        color: #000000;

        &__title{
            font-weight: 700;
            font-size: 24px;
            line-height: 32px;
        }

        &__description{
            font-weight: 400;
            font-size: 16px;
            line-height: 24px;
        }
    }
}
</style>