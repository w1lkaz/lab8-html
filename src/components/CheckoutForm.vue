<script setup>
import { reactive, ref, computed } from 'vue'
const props = defineProps({ available: Array, selectedId: Number })
const emit = defineEmits(['submit-application'])
const initial = () => ({ fio: '', tel: '', mail: '', housing: '', animals: 'net', experience: '', petId: props.selectedId || '', date: '', consent: false })
const form = reactive(initial())
const attempted = ref(false)
const saved = ref(false)
const error = computed(() => {
  if (form.fio.length < 3) return 'Введите ФИО.'
  if (!/^\+7[0-9]{10}$/.test(form.tel)) return 'Введите телефон в формате +79991234567.'
  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.mail)) return 'Введите корректный email.'
  if (!form.housing) return 'Выберите условия проживания.'
  if (form.experience.length < 20) return 'Опишите опыт (не менее 20 символов).'
  if (!props.available.some(p => p.id === form.petId)) return 'Выберите питомца.'
  if (!form.consent) return 'Подтвердите согласие.'
  return ''
})
function reset() {
  Object.assign(form, initial())
  attempted.value = false
  saved.value = false
}
function submit() {
  attempted.value = true
  saved.value = false
  if (error.value) return
  emit('submit-application', { ...form })
  reset()
  saved.value = true
}
</script>
<template>
<form class="form section__form" novalidate @submit.prevent="submit" @reset.prevent="reset">
<fieldset class="form__fieldset">
<legend class="form__legend">Контактные данные</legend>
<div class="form__row">
<label class="form__label" for="fio">ФИО *</label>
<input class="form__input" id="fio" v-model.trim="form.fio" maxlength="100" minlength="3" name="fio" required="" type="text"/>
</div>
<div class="form__row">
<label class="form__label" for="tel">Телефон *</label>
<input class="form__input" id="tel" v-model.trim="form.tel" name="telefon" pattern="\+7[0-9]{10}" placeholder="+79991234567" required="" type="tel"/>
</div>
<div class="form__row">
<label class="form__label" for="mail">Email *</label>
<input class="form__input" id="mail" v-model.trim="form.mail" name="email" required="" type="email"/>
</div>
</fieldset>
<fieldset class="form__fieldset">
<legend class="form__legend">Условия содержания</legend>
<div aria-labelledby="housing-label" class="form__row" role="radiogroup">
<span class="form__label" id="housing-label">Наличие своей жилплощади *</span>
<div class="form__radio-group">
<label class="form__radio-item" for="svoe">
<input class="form__radio" id="svoe" v-model="form.housing" name="jilye" required="" type="radio" value="svoe"/>
<span>Своё жильё</span>
</label>
<label class="form__radio-item" for="arenda">
<input class="form__radio" id="arenda" v-model="form.housing" name="jilye" type="radio" value="arenda"/>
<span>Арендованное</span>
</label>
<label class="form__radio-item" for="net">
<input class="form__radio" id="net" v-model="form.housing" name="jilye" type="radio" value="net"/>
<span>Нет постоянного</span>
</label>
</div>
</div>
<div class="form__row">
<label class="form__label" for="jivotnye">Есть ли другие животные?</label>
<select class="form__select" id="jivotnye" v-model="form.animals" name="drugie_jivotnye">
<option value="net">Нет</option>
<option value="koshka">Есть кошка</option>
<option value="sobaka">Есть собака</option>
<option value="oba">И кошка и собака</option>
</select>
</div>
</fieldset>
<fieldset class="form__fieldset">
<legend class="form__legend">Опыт и пожелания</legend>
<div class="form__row">
<label class="form__label" for="opyt">Опишите ваш опыт содержания животных *</label>
<textarea class="form__textarea" id="opyt" v-model.trim="form.experience" minlength="20" name="opyt" placeholder="Расскажите о вашем опыте" required="" rows="5"></textarea>
</div>
<div class="form__row">
<label class="form__label" for="pitomec">Какого питомца хотите?</label>
<select class="form__select" id="pitomec" v-model.number="form.petId" name="pitomec" required=""><option disabled value="">Выберите питомца</option><option v-for="pet in available" :key="pet.id" :value="pet.id">{{ pet.name }}</option></select>
</div>
<div class="form__row">
<label class="form__label" for="data">Дата визита в приют</label>
<input class="form__input" id="data" v-model="form.date" min="2026-01-01" name="data_vizita" type="date"/>
</div>
<div class="form__row">
<label class="form__checkbox-item" for="soglasie">
<input class="form__checkbox" id="soglasie" v-model="form.consent" name="soglasie" required="" type="checkbox"/>
<span>Я согласен(на) с правилами приюта и обработкой персональных данных *</span>
</label>
</div>
</fieldset>
<p v-if="attempted && error" role="alert" class="form-error">{{ error }}</p>
<p v-if="saved" role="status">Анкета сохранена.</p>
<div class="form__buttons">
<button class="button button_primary" type="submit">Отправить анкету</button>
<button class="button button_secondary" type="reset">Очистить</button>
</div>
</form>
</template>
