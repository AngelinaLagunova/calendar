<template>
  <div className="select">

    <label for="langSelect">Язык: </label>
    <select id="langSelect" v-model="language" @change="changeLanguage">
      <option value="ru">Русский</option>
      <option value="en">Английский</option>
    </select>

  </div>
  <div class="calendar">
    <div class="header">

      <button @click="prev">&lt;</button>
      <span>{{ monthYearLabel }}</span>
      <button @click="next">&gt;</button>

    </div>

    <div className="weekdays">
      <div v-for="day in weekdays" :key="day" className="weekday">{{ day }}</div>
    </div>

    <div className="days">
      <div v-for="blank in blanks" :key="blank" className="day blank"></div>
      <div v-for="day in dates" :key="day" :class="['day', { 'selected': isSelected(day) }]" @click="selectDate(day)">
        {{ day }}
      </div>
    </div>
  </div>
  <p>
    {{selectTextLabel}}: {{selectedDate.getDate()}}.{{selectedDate.getMonth() + 1}}.{{selectedDate.getFullYear()}}
  </p>
</template>

<script>
  export default {
    props: {
      initialDate: {
        type: String,
        default: null,
      },
    },
    data() {
      let initDate = this.initialDate ? new Date(this.initialDate) : new Date();

      return {
        language: 'ru',
        currentYear: initDate.getFullYear(),
        currentMonth: initDate.getMonth(),
        selectedDate: initDate,

        months: {
          ru: [
            'Январь', 'Февраль', 'Март', 'Апрель', 'Май', 'Июнь',
            'Июль', 'Август', 'Сентябрь', 'Октябрь', 'Ноябрь', 'Декабрь'
          ],
          en: [
            'January', 'February', 'March', 'April', 'May', 'June', 
            'July', 'August', 'September', 'October', 'November', 'December'
          ],
        },
        weekdaysShort: {
          ru: ['Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб', 'Вс',],
          en: ['Mo', 'Tu', 'We', 'Th', 'Fr', 'Sa', 'Su'],
        },
        selectText: {
          ru: "Выбрана дата",
          en: "Selected date",
        },
      };
    },
    computed: {
      monthYearLabel() {
        return this.months[this.language][this.currentMonth] + " " + this.currentYear;
      },
      dates() {
        return new Date(this.currentYear, this.currentMonth + 1, 0).getDate();
      },
      firstDay() {
        return new Date(this.currentYear, this.currentMonth, 1).getDay();
      },
      blanks() {
        return Array.from({ length: this.firstDay - 1 }, (_, i) => i);
      },
      weekdays() {
        return this.weekdaysShort[this.language];
      },
      selectTextLabel(){
        return this.selectText[this.language];
      }
    },
    methods: {
      next() {
        if (this.currentMonth === 11) {
          this.currentMonth = 0;
          this.currentYear++;
        } 
        else {
          this.currentMonth++;
        }
      },
      prev() {
        if (this.currentMonth === 0) {
          this.currentMonth = 11;
          this.currentYear--;
        } 
        else {
          this.currentMonth--;
        }
      },
      selectDate(day) {
        const selected = new Date(this.currentYear, this.currentMonth, day);
        this.selectedDate = selected;
      },
      isSelected(day) {
        const date = new Date(this.currentYear, this.currentMonth, day);
        return (
          date.toDateString() === this.selectedDate.toDateString()
        );
      },
    },
    watch: {
      initialDate(newVal) {
        if (newVal) {
          const date = new Date(newVal);
          this.currentYear = date.getFullYear();
          this.currentMonth = date.getMonth();
          this.selectedDate = date;
        }
      },
      changeLanguage(newLang) {
        this.language = newLang;
      },
    },
  };
</script>

<style scoped>
  .select {
    margin: 1vw 0;
  }
  .calendar {
    width: 30vw;
    border: 0.1vw solid #ccccccff;
    user-select: none;
  }
  .header {
    display: flex;
    justify-content: space-between;
    padding: 10px;
  }
  .weekdays, .days {
    display: flex;
    flex-wrap: wrap;
  }
  .weekday, .day {
    width: 13%;
    text-align: center;
    padding: 10px 0;
    border: 0.2vw solid #ffffffff;
  }
  .day {
    cursor: pointer;
  }
  .day.selected {
    border: 0.2vw solid #0c7ffaff;
  }
  .blank {
    background: transparent;
    cursor: default;
  }
</style>