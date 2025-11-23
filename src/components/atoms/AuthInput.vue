<template>
  <div 
    class="input-wrapper" 
    :class="{ 
      'dolu': isFocused || (inputValue && inputValue.length > 0),
      'phone-mode': isPhone,
      'date-mode': type === 'date'
    }"
  >
    
    <div v-if="isPhone" class="phone-prefix">
      <img src="https://upload.wikimedia.org/wikipedia/commons/b/b4/Flag_of_Turkey.svg" class="flag-icon" alt="TR" />
      <i class="fa-solid fa-caret-down prefix-arrow"></i>
      <span class="country-code">+90</span>
    </div>

    <template v-if="type === 'date'">
      <date-picker 
        v-model:value="inputValue" 
        value-type="format" 
        format="DD.MM.YYYY"
        :placeholder="placeholder"
        :editable="false" 
        :clearable="false"
        :lang="tr" 
        :disabled-date="disabledFutureDates"
        :input-class="'custom-input date-input'"
        popup-class="custom-popup"
        :open="calendarOpen" 
        @open="onCalendarOpen"
        @close="onCalendarClose"
      >
        <template #icon-calendar>
          <i class="fa-regular fa-calendar custom-icon calendar-icon-fix"></i>
        </template>
        <template #footer>
          <div class="calendar-footer">
            <button class="footer-btn clear-btn" @click.stop="clearDate">Temizle</button>
            <button class="footer-btn today-btn" @click.stop="selectToday">Bugün</button>
          </div>
        </template>
      </date-picker>
    </template>


    <template v-else>
      <input 
        :type="showPassword ? 'text' : type" 
        v-model="inputValue"
        @focus="isFocused = true"
        @blur="isFocused = false"
        @input="handleInput" 
        class="custom-input"
        :class="{ 'phone-padding': isPhone }" 
        :placeholder="isPhone ? placeholder : ''"
        :maxlength="isPhone ? 14 : 255" 
      />
      
      <span v-if="!isPhone" class="floating-label">{{ placeholder }}</span>
    </template>
    
    
    <template v-if="type !== 'date' && !isPhone">
      <i 
        v-if="type === 'password'" 
        class="fa-regular password-icon" 
        :class="showPassword ? 'fa-eye-slash' : 'fa-eye'"
        @mouseenter="showPassword = true"
        @mouseleave="showPassword = false"
      ></i>

      <i 
        v-else-if="iconClass" 
        :class="iconClass"
        class="custom-icon"
      ></i>
    </template>

  </div>
</template>

<script>
import DatePicker from 'vue-datepicker-next';
import 'vue-datepicker-next/index.css';
import tr from 'vue-datepicker-next/locale/tr';
import moment from 'moment'; 

export default {
  components: { DatePicker },
  props: {
    placeholder: String,
    type: { type: String, default: 'text' },
    iconClass: String,
    isPhone: Boolean 
  },
  data() {
    return {
      inputValue: '', 
      isFocused: false,
      showPassword: false,
      tr: tr,
      calendarOpen: false
    }
  },
  methods: {
    disabledFutureDates(date) {
      return date > new Date();
    },
    onCalendarOpen() {
      this.calendarOpen = true;
      this.isFocused = true;
    },
    onCalendarClose() {
      this.calendarOpen = false;
      this.isFocused = false;
    },
    clearDate() {
      this.inputValue = ''; 
      this.calendarOpen = false;
      this.isFocused = false;
    },
    selectToday() {
      this.inputValue = moment().format('DD.MM.YYYY');
      this.calendarOpen = false;
      this.isFocused = false;
    },
    
    // --- YENİ: TELEFON FORMATLAMA ---
    handleInput(e) {
      if (!this.isPhone) return; // Sadece telefon için çalışsın

      // 1. Sadece rakamları al
      let rawValue = e.target.value.replace(/\D/g, '');

      // 2. İlk karakter 0 ise sil (501... formatı için)
      if (rawValue.startsWith('0')) {
        rawValue = rawValue.substring(1);
      }

      // 3. En fazla 10 rakam al
      rawValue = rawValue.substring(0, 10);

      // 4. Formatla (5XX XXX XX XX)
      let formattedValue = '';
      if (rawValue.length > 0) {
        formattedValue += rawValue.substring(0, 3);
      }
      if (rawValue.length > 3) {
        formattedValue += ' ' + rawValue.substring(3, 6);
      }
      if (rawValue.length > 6) {
        formattedValue += ' ' + rawValue.substring(6, 8);
      }
      if (rawValue.length > 8) {
        formattedValue += ' ' + rawValue.substring(8, 10);
      }

      this.inputValue = formattedValue;
    }
  }
}
</script>

<style scoped>
/* --- KAPSAYICI --- */
.input-wrapper {
  position: relative;
  width: 100%;
  margin-bottom: 15px;
  background-color: #fff;
  border: 1px solid #e6e6e6;
  border-radius: 4px;
  height: 60px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  transition: all 0.2s;
}

.input-wrapper.dolu,
.input-wrapper:focus-within {
  border-color: #e6e6e6; 
}

.input-wrapper.date-mode {
  cursor: pointer;
}

/* --- INPUT STİLİ --- */
.custom-input {
  width: 100%;
  height: 100%;
  background: transparent;
  border: none;
  outline: none;
  color: #333;
  font-size: 15px;
  font-weight: 500;
  /* Varsayılan padding */
  padding: 25px 15px 5px 15px; 
  font-family: inherit; /* Font ailesi aynı olsun */
}

/* Telefon modu için padding'i ortala (Çünkü label yukarı çıkmıyor) */
.custom-input.phone-padding {
  padding: 0 15px 0 95px !important; /* Yükseklik ortalı, soldan boşluklu */
}

/* --- DATEPICKER --- */
:deep(.mx-datepicker) { width: 100%; height: 100%; }
:deep(.mx-input-wrapper) { height: 100%; display: flex; align-items: center; }
:deep(.date-input) {
  height: 100%;
  padding: 0 12px !important; 
  border: none !important;
  box-shadow: none !important;
  background: transparent !important;
  font-size: 15px;
  color: #333 !important; 
  cursor: pointer;
}
:deep(.mx-icon-calendar) {
  position: absolute; right: 12px !important; top: 50% !important; transform: translateY(-50%) !important;
  color: #777; font-size: 18px; cursor: pointer; pointer-events: none;
}
.calendar-icon-fix { padding: 0 !important; }

.calendar-footer {
  display: flex; justify-content: space-between; padding: 10px 15px; border-top: 1px solid #e6e6e6; background-color: #fff;
}
.footer-btn {
  background: none; border: none; font-size: 14px; font-weight: 500; cursor: pointer; padding: 5px 10px; border-radius: 4px; transition: background-color 0.2s;
}
.clear-btn, .today-btn { color: #007bff; }
.footer-btn:hover { background-color: #f0f8ff; }

/* --- TELEFON MODU --- */
.phone-prefix {
  position: absolute; left: 15px; top: 50%; transform: translateY(-50%);
  display: flex; align-items: center; gap: 6px; z-index: 5;
}
.flag-icon { width: 24px; height: auto; box-shadow: 0 0 1px rgba(0,0,0,0.3); }
.prefix-arrow { font-size: 10px; color: #555; margin-right: 2px; }
.country-code { font-size: 15px; font-weight: 600; color: #002d58; }

/* --- YÜZEN ETİKET --- */
.floating-label {
  position: absolute; left: 15px; top: 50%; transform: translateY(-50%);
  font-size: 15px; color: #666; transition: all 0.2s ease; pointer-events: none; z-index: 1;
}
.input-wrapper.dolu .floating-label {
  top: 10px; transform: none; font-size: 11px; font-weight: 700; color: #00704A;
}

/* --- DİĞER İKONLAR --- */
.password-icon, .custom-icon {
  position: absolute; right: 15px; top: 50%; transform: translateY(-50%);
  color: #777; font-size: 18px; padding: 10px; z-index: 10; cursor: pointer;
}
</style>