<script setup>
defineProps({ favoriteCount: Number, page: { type: String, required: true } })
</script>
<template>
<header class="header page__header">
<div class="header__container">
<h1 class="header__title">Приют для животных «Верный друг»</h1>
<nav aria-label="Основная навигация" class="nav header__nav">
<ul class="nav__list">
<li class="nav__item"><a class="nav__link" :class="{ nav__link_active: page === 'index.html' }" :aria-current="page === 'index.html' ? 'page' : undefined" href="index.html">Главная</a></li>
<li class="nav__item"><a class="nav__link" :class="{ nav__link_active: page === 'catalog.html' }" :aria-current="page === 'catalog.html' ? 'page' : undefined" href="catalog.html">Питомцы</a></li>
<li class="nav__item"><a class="nav__link" :class="{ nav__link_active: page === 'detail.html' }" :aria-current="page === 'detail.html' ? 'page' : undefined" href="detail.html">Карточка питомца</a></li>
<li class="nav__item"><a class="nav__link" :class="{ nav__link_active: page === 'collection.html' }" :aria-current="page === 'collection.html' ? 'page' : undefined" href="collection.html">Хочу забрать ({{ favoriteCount }})</a></li>
<li class="nav__item"><a class="nav__link" :class="{ nav__link_active: page === 'checkout.html' }" :aria-current="page === 'checkout.html' ? 'page' : undefined" href="checkout.html">Анкета опекуна</a></li>
</ul>
</nav>
</div>
</header>
</template>
<style lang="scss" scoped>
@use "../assets/scss/variables" as *;
.header {
    background-color: $color-primary;
    color: #ffffff;
    padding: $gap-lg 0;

    &__container {
        width: 100%;
        padding: 0 $gap-md;
    }

    &__title {
        margin: 0 0 $gap-md;
        font-size: 22px;
        font-weight: 600;

        @media (min-width: 768px) {
            font-size: 26px;
        }
    }
}

// Навигация на Flexbox (Mobile First: колонка -> ряд на планшете)
.nav {
    &__list {
        display: flex;
        flex-direction: column;
        gap: $gap-sm;
        margin: 0;
        padding: 0;
        list-style: none;

        @media (min-width: 768px) {
            flex-direction: row;
            flex-wrap: wrap;
        }
    }

    &__link {
        display: block;
        padding: 8px 14px;
        color: #ffffff;
        text-decoration: none;
        background-color: rgba(255, 255, 255, 0.16);
        border-radius: 6px;
        transition: background-color $transition;

        &:hover {
            background-color: rgba(255, 255, 255, 0.28);
        }

        &:focus-visible {
            outline: 3px solid #ffffff;
            outline-offset: 2px;
        }

        &_active {
            background-color: $bg-card;
            color: $color-primary-dark;
            font-weight: 600;
        }
    }
}

</style>
