<script setup>

</script>

<template>
    <section class="hero" id="hero">
        <div class="hero__container">
            <div class="hero__container__info-items">
                <h1 class="hero__container__info-items__title">
                    Blanko template
                </h1>
                <p class="hero__container__info-items__description">
                    Lorem ipsum dolor sit amet, consectetur adipiscing elit. Odio mauris porttitor amet volutpat.
                </p>
                <div class="hero__container__info-items__buttons">
                    <button class="hero__container__info-items__buttons__button button-purchase">
                        Purchase template
                    </button>
                    <button class="hero__container__info-items__buttons__button button-Other">
                        Other templates
                    </button>
                </div>
            </div>
            <img class="hero__container__img" src="../assets/HeroImage.png" alt="">
        </div>
    </section>
</template>

<style scoped lang='scss'>
.hero{
    display: flex;
    justify-content: center;
    background-color: #FF7143;

    &__container{
        max-width: 90rem;
        width: 100%;
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 0 5rem;

        @media (max-width: 80rem){
            display: flex;
            justify-content: center;
            padding: 9rem 3rem 3rem;
            text-align: center;
        }

        @media (max-width: 30rem){
            display: flex;
            justify-content: center;
            padding: 8rem 1rem 1rem;
            text-align: center;
        }


        &__info-items{
            max-width: 39.5rem;
            width: 100%;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 1.375rem;
    
            &__title{
                font-weight: 700;
                font-size: 4.5rem;
                line-height: 4.5rem;
                color: #000000;
            }
    
            &__description{
                font-weight: 500;
                font-style: 'Regular', sans-serif;
                font-size: 1.125rem;
                line-height: 1.6875rem;
                text-align: center;
                color: #000000;
                margin-top: 0.3125rem;
            }
    
            &__buttons{
                display: flex;
                gap: 0.5rem;

                @media (max-width: 30rem){
                    display: flex;
                    flex-direction: column;
                    gap: 0.5rem;
                }
    
                &__button{
                    font-weight: 700;
                    font-size: 18px;
                    line-height: 24px;
                    border: none;
                    border-radius: 0.375rem;
                    padding: 1.25rem 2rem;
                    cursor: pointer;
                }
            }
        }
    }

}

.button-purchase{
    background-color: #000000;
    color: #FFFFFF;
}

@media (max-width: 80rem){
    .hero__container__img{
        display: none;
    }
}
</style>