<script setup>
import AppHeader from './components/AppHeader.vue'
import AppFooter from './components/AppFooter.vue'
import PageSection from './components/PageSection.vue'
import ItemList from './components/ItemList.vue'
import initialPets from './pets.js'
import { ref, reactive, computed, watch, onMounted } from 'vue'
import FilterBar from './components/FilterBar.vue'
import CheckoutForm from './components/CheckoutForm.vue'
const pets = ref([])
const favorites = ref([])
const applications = ref([])
const loaded = ref(false)
const selectedId = Number(new URLSearchParams(location.search).get('pet'))
const filters = reactive({ search: '', species: '', gender: '', ready: false, sort: '' })
const showCollection = ref(false)
onMounted(() => {
  pets.value = JSON.parse(localStorage.getItem('lab8-pets') || 'null') || initialPets
  favorites.value = JSON.parse(localStorage.getItem('lab8-favorites') || '[]')
  applications.value = JSON.parse(localStorage.getItem('lab8-applications') || '[]')
  localStorage.setItem('lab8-pets', JSON.stringify(pets.value))
  loaded.value = true
})
watch(favorites, value => localStorage.setItem('lab8-favorites', JSON.stringify(value)), { deep: true })
watch(applications, value => localStorage.setItem('lab8-applications', JSON.stringify(value)), { deep: true })
const filteredAndSortedItems = computed(() => {
  const result = pets.value.filter(pet =>
    pet.name.toLowerCase().includes(filters.search.toLowerCase()) &&
    (!filters.species || pet.species === filters.species) &&
    (!filters.gender || pet.gender === filters.gender) &&
    (!filters.ready || (pet.isVaccinated && !pet.isAdopted)))
  if (filters.sort === 'asc') return [...result].sort((a, b) => a.ageMonths - b.ageMonths)
  if (filters.sort === 'desc') return [...result].sort((a, b) => b.ageMonths - a.ageMonths)
  return result
})
const selectedPets = computed(() => pets.value.filter(p => favorites.value.includes(p.id)))
const favoriteCount = computed(() => selectedPets.value.length)
const waitingCount = computed(() => filteredAndSortedItems.value.filter(p => !p.isAdopted).length)
function resetFilters() { Object.assign(filters, { search: '', species: '', gender: '', ready: false, sort: '' }) }
function toggleFavorite(id) {
  if (favorites.value.includes(id)) favorites.value = favorites.value.filter(x => x !== id)
  else favorites.value.push(id)
}
function openAdoptionForm(id) { location.href = 'checkout.html?pet=' + id }
function saveApplication(form) {
  // сохраняем только номер питомца и кличку, без личных данных
  applications.value.push({ id: Date.now(), pet: pets.value.find(p => p.id === form.petId).name })
}
const page = location.pathname.split('/').pop() || 'index.html'
const available = computed(() => pets.value.filter(pet => !pet.isAdopted))
</script>
<template>
<div class="page">
<AppHeader :page="page" :favorite-count="favoriteCount" />
<a class="donate-btn page__donate-btn" href="checkout.html"><span class="donate-btn__icon" aria-hidden="true">♥</span> Помочь приюту</a>
<main v-if="page === 'index.html'" class="main page__main">
<section class="section main__section">
<h2 class="section__title">О нашем приюте</h2>
<p class="section__text">
          Мы верим, что у каждого животного должен быть свой человек. В нашем
          приюте живут собаки и кошки, которые по разным причинам остались без
          хозяев. Мы ухаживаем за ними, кормим, лечим и очень ждем, когда они
          встретят свою семью.
        </p>
<p class="section__text">
          Приют работает с <time datetime="2015">2015 года</time>. Мы забираем
          кошек и собак с улицы, лечим их и ищем новый дом. За всё время дом
          нашли больше 1200 животных.
        </p>
</section>
<section class="section main__section">
<h2 class="section__title">Чем мы занимаемся</h2>
<div class="info-list section__info-list">
<article class="info-card info-list__item">
<h3 class="info-card__title">Спасение животных</h3>
<p class="info-card__text">
              Забираем животных с улицы, лечим травмы и социализируем.
            </p>
</article>
<article class="info-card info-list__item">
<h3 class="info-card__title">Поиск дома</h3>
<p class="info-card__text">
              Общаемся с людьми, которые хотят забрать питомца, и заключаем
              договор.
            </p>
</article>
<article class="info-card info-list__item">
<h3 class="info-card__title">Просвещение</h3>
<p class="info-card__text">
              Рассказываем, как правильно обращаться с животными и ухаживать за
              ними.
            </p>
</article>
</div>
</section>
<section class="section main__section">
<h2 class="section__title">Куда перейти</h2>
<ul class="nav-guide section__list">
<li class="nav-guide__item">
<a class="nav-guide__link" href="catalog.html">Каталог питомцев</a>
            — тут все животные
          </li>
<li class="nav-guide__item">
<a class="nav-guide__link" href="detail.html">Карточка питомца</a> —
            подробно про одного
          </li>
<li class="nav-guide__item">
<a class="nav-guide__link" href="collection.html">Хочу забрать</a> —
            ваш список выбранных
          </li>
<li class="nav-guide__item">
<a class="nav-guide__link" href="checkout.html">Анкета опекуна</a> —
            форма для желающих
          </li>
</ul>
</section>
</main>
<main v-if="page === 'catalog.html'" class="main page__main">
    <PageSection>
      <template #header><h2 class="section__title">Наши питомцы</h2></template>
      <p class="section__text">Здесь представлены питомцы приюта и животные, которые уже нашли дом.</p>
      <FilterBar  :model-value="filters" @update:model-value="Object.assign(filters, $event)" @reset="resetFilters" />
      <p>Ожидают пристройства: {{ waitingCount }}</p>
      <button class="button button_secondary" @click="showCollection = !showCollection">{{ showCollection ? 'Скрыть выбранных' : 'Показать выбранных' }}</button>
      <div v-show="showCollection"><p>Выбрано: {{ favoriteCount }}</p><p v-for="pet in selectedPets" :key="pet.id">{{ pet.name }}</p></div>
      <ItemList :items="filteredAndSortedItems" :favorites="favorites" @toggle-favorite="toggleFavorite" @open-adoption-form="openAdoptionForm" @reset="resetFilters" />
      <template #footer><p class="section__text">Найдено: {{ filteredAndSortedItems.length }}</p></template>
    </PageSection>
  </main>
<main v-if="page === 'detail.html'" class="main page__main">
<article class="pet-profile main__profile">
<h2 class="pet-profile__title">Мурка</h2>
<figure class="pet-profile__figure">
<img alt="Кошка Мурка, трёхцветная, сидит на подоконнике" class="pet-profile__image" src="/img/img2.webp"/>
<figcaption class="pet-profile__caption">
            Мурка, 2 года, трёхцветная кошка
          </figcaption>
</figure>
<section class="section pet-profile__section">
<h3 class="section__subtitle">Описание</h3>
<p class="section__text">
            Мурка, 2 года, трёхцветная кошка Мурка — добрая и контактная кошка.
            Ей 2 года. Она любит играть с бантиками и спать на мягком пледе.
            Мурка ищет заботливых хозяев, которые будут её любить и баловать.
            Если вы хотите подарить дом этой трёхцветной малышке, приходите
            знакомиться! в <time datetime="2025-03">марте 2025 года</time>. Её
            нашли в подвале дома. Она быстро привыкла, ходит в лоток, точит
            когти о когтеточку.
          </p>
</section>
<section class="section pet-profile__section">
<h3 class="section__subtitle">Характеристики</h3>
<div class="table-wrap">
<table class="data-table section__table">
<caption class="data-table__caption">
                Основные данные о питомце
              </caption>
<thead class="data-table__head">
<tr class="data-table__row">
<th class="data-table__th" scope="col">Параметр</th>
<th class="data-table__th" scope="col">Значение</th>
</tr>
</thead>
<tbody class="data-table__body">
<tr class="data-table__row">
<th class="data-table__th data-table__th_row" scope="row">
                    Вид
                  </th>
<td class="data-table__td">Кошка</td>
</tr>
<tr class="data-table__row">
<th class="data-table__th data-table__th_row" scope="row">
                    Возраст
                  </th>
<td class="data-table__td">2 года</td>
</tr>
<tr class="data-table__row">
<th class="data-table__th data-table__th_row" scope="row">
                    Пол
                  </th>
<td class="data-table__td">Женский</td>
</tr>
<tr class="data-table__row">
<th class="data-table__th data-table__th_row" scope="row">
                    Окрас
                  </th>
<td class="data-table__td">Трёхцветный</td>
</tr>
<tr class="data-table__row">
<th class="data-table__th data-table__th_row" scope="row">
                    Вес
                  </th>
<td class="data-table__td">3,8 кг</td>
</tr>
<tr class="data-table__row">
<th class="data-table__th data-table__th_row" scope="row">
                    Стерилизация
                  </th>
<td class="data-table__td">Да</td>
</tr>
<tr class="data-table__row">
<th class="data-table__th data-table__th_row" scope="row">
                    Вакцинация
                  </th>
<td class="data-table__td">Полный курс</td>
</tr>
<tr class="data-table__row">
<th class="data-table__th data-table__th_row" scope="row">
                    Статус
                  </th>
<td class="data-table__td">Ищет дом</td>
</tr>
</tbody>
<tfoot class="data-table__foot">
<tr class="data-table__row">
<td class="data-table__td data-table__td_footer" colspan="2">
                    Актуально на <time datetime="2026-02-01">01.02.2026</time>
</td>
</tr>
</tfoot>
</table>
</div>
</section>
<section class="section pet-profile__section">
<h3 class="section__subtitle">Ещё фотографии</h3>
<div class="pet-profile__gallery">
<figure class="pet-profile__figure pet-profile__figure_gallery">
<img alt="Мурка играет с игрушечной мышкой" class="pet-profile__image pet-profile__image_thumb" src="/img/img5.webp"/>
<figcaption class="pet-profile__caption">
                Мурка играет с игрушкой
              </figcaption>
</figure>
<figure class="pet-profile__figure pet-profile__figure_gallery">
<img alt="Мурка спит на кресле, свернувшись клубком" class="pet-profile__image pet-profile__image_thumb" src="/img/img6.webp"/>
<figcaption class="pet-profile__caption">
                Мурка отдыхает на кресле
              </figcaption>
</figure>
</div>
</section>
<section class="section pet-profile__section">
<h3 class="section__subtitle">Хотите забрать?</h3>
<div class="pet-profile__actions">
<a class="button button_primary" href="checkout.html?pet=1">Заполнить анкету опекуна</a>
<button class="button button_secondary" @click="toggleFavorite(1)">{{ favorites.includes(1) ? 'Убрать из списка' : 'Добавить в список «Хочу забрать»' }}</button>
</div>
</section>
</article>
</main>
<main v-if="page === 'collection.html'" class="main page__main">
<section class="section main__section">
<h2 class="section__title">Список «Хочу забрать»</h2>
<p class="section__text">
          Тут животные, которых вы добавили в избранное.
        </p>
<div class="table-wrap">
<table class="data-table section__table">
<caption class="data-table__caption">
              Выбранные питомцы
            </caption>
<thead class="data-table__head">
<tr class="data-table__row">
<th class="data-table__th" scope="col">Вид</th>
<th class="data-table__th" scope="col">Кличка</th>
<th class="data-table__th" scope="col">Возраст</th>
<th class="data-table__th" scope="col">Действие</th>
</tr>
</thead>
<tbody class="data-table__body"><tr v-for="pet in selectedPets" :key="pet.id"><td class="data-table__td">{{ pet.species }}</td><td class="data-table__td">{{ pet.name }}</td><td class="data-table__td">{{ pet.ageMonths }} мес.</td><td class="data-table__td"><button class="button button_secondary" @click="toggleFavorite(pet.id)">Удалить</button></td></tr><tr v-if="!favoriteCount"><td colspan="4">Список пуст</td></tr></tbody>
<tfoot class="data-table__foot">
<tr class="data-table__row">
<td class="data-table__td data-table__td_footer" colspan="4">
Выбрано питомцев: {{ favoriteCount }}
</td>
</tr>
</tfoot>
</table>
</div>
</section>
<section class="section main__section">
<h3 class="section__subtitle">Отправленные анкеты</h3>
<ul><li v-for="application in applications" :key="application.id">{{ application.pet }} — анкета сохранена</li><li v-if="!applications.length">Анкет пока нет.</li></ul>
</section>
</main>
<main v-if="page === 'checkout.html'" class="main page__main">
<section class="section main__section">
<h2 class="section__title">Анкета опекуна</h2>
<p class="section__text">Заполните форму, чтобы забрать питомца. Поля со звёздочкой (*) обязательные.</p>
<CheckoutForm v-if="loaded" :available="available" :selected-id="selectedId" @submit-application="saveApplication" />
</section>
</main>
<aside v-if="page === 'index.html'" aria-label="Информация для волонтёров" class="aside page__aside">
<h2 class="aside__title">Волонтёрам</h2>
<p class="aside__text">
        Нам нужны волонтёры: выгул собак, уборка вольеров, фотосъёмка. Пишите
        сюда:
        <a class="aside__link" href="mailto:volunteer@verny-drug.ru">volunteer@verny-drug.ru</a>
</p>
</aside>
<aside v-if="page === 'catalog.html'" aria-label="Полезный совет" class="aside page__aside">
<h2 class="aside__title">Совет</h2>
<p class="aside__text">
        Перед тем как забрать животное, лучше приехать в приют
        и познакомиться с ним лично.
    </p>
</aside>
<aside v-if="page === 'detail.html'" aria-label="Контакты куратора" class="aside page__aside">
<h3 class="aside__title">Куратор</h3>
<p class="aside__text">Волонтёр Анна</p>
<address class="aside__contacts">
        Телефон:
        <a class="aside__link" href="tel:+79990001122">+7 (999) 000-11-22</a>
</address>
</aside>
<aside v-if="page === 'collection.html'" aria-label="Памятка по документам" class="aside page__aside">
<h2 class="aside__title">Документы</h2>
<p class="aside__text">
        Для оформления договора ответственного содержания понадобится паспорт.
      </p>
</aside>
<aside v-if="page === 'checkout.html'" aria-label="Порядок рассмотрения анкеты" class="aside page__aside">
<h3 class="aside__title">Что дальше?</h3>
<p class="aside__text">
        После отправки анкеты с вами свяжется куратор в течение двух рабочих дней.
        Решение принимается после личного знакомства с животным.
    </p>
</aside>
<AppFooter />
</div>
</template>
