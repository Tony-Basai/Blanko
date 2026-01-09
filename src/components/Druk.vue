<script setup>
import { ref } from 'vue'

const cards = ref([
  {
    description: 'Join a community of industry leading professionals. Join a community of industry leading professionals.',
    author: 'Laura Paula',
    director: 'Director @Company',
  },
  {
    description: 'Join a community of industry leading professionals. Join a community of industry leading professionals.',
    author: 'Laura Paula',
    director: 'Director @Company',
  },
])

const currentIndex = ref(0)
const direction = ref('next')

function nextSlide() {
  if (currentIndex.value === 0) {
    direction.value = 'next'
    currentIndex.value = 1
  }
}
function prevSlide() {
  if (currentIndex.value === 1) {
    direction.value = 'prev'
    currentIndex.value = 0
  }
}
</script>

<template>
  <section class="druk">
    <div class="druk__wrapper">
      <Transition :name="direction === 'next' ? 'slide-right' : 'slide-left'" mode="out-in">
        <div class="druk__container" :key="currentIndex">
          <img class="druk__container__title-img" src="../assets/DrukImage.svg" alt="" />
          <h3 class="druk__container__description">{{ cards[currentIndex].description }}</h3>
          <div class="druk__container__info-company">
            <h5 class="druk__container__info-company__autor">{{ cards[currentIndex].author }}</h5>
            <p class="druk__container__info-company__director">{{ cards[currentIndex].director }}</p>
          </div>
        </div>
      </Transition>

      <div class="druk__buttons">
        <button @click="prevSlide" class="druk__buttons__button"></button>
        <button @click="nextSlide" class="druk__buttons__button"></button>
      </div>
    </div>
  </section>
</template>

<style scoped lang="scss">
.druk {
  display: flex;
  justify-content: center;
  background-color: #000;
  color: #fff;
  padding: 6.25rem 0;

  @media (max-width: 80rem){
    padding: 5.25rem 3rem;
  }
  
  @media (max-width: 30rem){
    padding: 4rem 1rem;
  }

  &__wrapper {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 2rem;
    overflow: hidden;
    width: 100%;
    max-width: 40rem;
    min-height: 25rem;
  }

  &__container {
    max-width: 38.125rem;
    width: 100%;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 2.5rem;
    text-align: center;
    
    &__title-img{
      max-width: 6.25rem;
      width: 100%;
    }

    &__description{
      font-weight: 400;
      font-size: 2.5rem;
      line-height: 3rem;
      text-align: center;
    }

    &__info-company{
      display: flex;
      flex-direction: column;
      
      &__autor{
        font-weight: 700;
        font-size: 1.125rem;
        line-height: 1.6875rem;
        text-align: center;
      }

      &__director{
        font-weight: 400;
        font-size: 1rem;
        line-height: 1.5rem;
        text-align: center;
        color: #FFFFFFB2;
      }
    }
  }

  &__buttons {
    display: flex;
    gap: 1rem;
    
    &__button {
      width: 1.5rem;
      height: 1.5rem;
      background: #ffffff33;
      border: none;
      cursor: pointer;
  
      &:hover {
        background: #fff;
      }
    }
  }
}

/* --- Анимации перехода --- */
.slide-right-enter-active,
.slide-right-leave-active,
.slide-left-enter-active,
.slide-left-leave-active {
  transition: all 0.5s ease;
}

/* Вправо */
.slide-right-enter-from {
  opacity: 0;
  transform: translateX(100%);
}
.slide-right-leave-to {
  opacity: 0;
  transform: translateX(-100%);
}

/* Влево */
.slide-left-enter-from {
  opacity: 0;
  transform: translateX(-100%);
}
.slide-left-leave-to {
  opacity: 0;
  transform: translateX(100%);
}
</style>
