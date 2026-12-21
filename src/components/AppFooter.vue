<template>
<footer class="footer page__footer">
<div class="footer__container">
<p class="footer__copyright">© <time datetime="2026">2026</time> Приют «Верный друг». Все права защищены.</p>
<address class="footer__contacts">
            Телефон: <a class="footer__link" href="tel:+74951234567">+7 (495) 123-45-67</a><br/>
            Почта: <a class="footer__link" href="mailto:info@verny-drug.ru">info@verny-drug.ru</a>
</address>
</div>
</footer>
</template>
<style lang="scss" scoped>
@use "../assets/scss/variables" as *;
.footer {
    background-color: $bg-soft;
    border-top: 1px solid $color-border;
    color: $color-text-muted;
    padding: $gap-lg 0;

    &__container {
        width: 100%;
        padding: 0 $gap-md;
    }

    &__copyright {
        margin: 0 0 6px;
    }

    &__contacts {
        font-style: normal;
        font-size: 14px;
    }

    &__link {
        color: $color-primary-dark;
        text-decoration: none;

        &:hover {
            text-decoration: underline;
        }

        &:focus-visible {
            outline: 3px solid $color-accent;
            outline-offset: 2px;
        }
    }
}

</style>
