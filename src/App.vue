<script>
export default {
  data(){return {
    cur: null,    // 현재 입력값 저장용
    output: ''    // 화면 표시용
  }},

  methods: {
    operation(e){
      //이벤트 발생 시 이벤트의 값을 전달
      const n = e.currentTarget.value;
      // console.log(n);

      //C 리셋 버튼
      if(n==='C'){
        this.cur ='';
        this.output = '';
        return;
      }

      //= 버튼 : 리셋
      if(n === '='){
        this.calculator();
        return;
      }
      this.cur = (this.cur === null || this.cur === '') ? n : (this.cur + n);
      this.output = this.cur;

      // 숫자,연산자,. 확인
    },
    //연산자 찾기 함수
    calculator(){
      let operator = '';
      if(this.cur.includes('+')){
        operator = '+';
      }
      else if (this.cur.includes('-')){
        operator='-';
      }
      else if (this.cur.includes('*')){
        operator='*';
      }
      else if (this.cur.includes('/')){
        operator='/';
      }
      else { //연산자 없다면 : 함수 호출 전으로 돌아감
        return;
      }

      //연산자 기준 왼쪽, 오른쪽 분리 => split()
      const parts = this.cur.split(operator); //operator를 기준으로 문자열을 자름
      const left = Number(parts[0]); //왼쪽에 파트나눈 0번째 인덱스
      const right = Number(parts[1]); //오른쪽에 파트 나눈 1번째 인덱스
      //연산 결과값을 저장할 변수 선언 : result =>초기화
      let result = 0;
      if(operator==='+'){
        result = left + right;
      }
      else if(operator === '-') result = left - right;
      else if(operator === '*') result = left * right;
      else if(operator === '/') result = left / right;

      this.output = String(result);
      this.cur = String(result);
      }
  },
}
</script>

<template>
  <div class="calculator">
    <form name="forms">
      <input type="text" v-model="output" name="output" readonly />
      <input type="button" class="clear" value="C" @click="operation($event)" />
      <input type="button" class="operator" value="/" @click="operation($event)" />
      <input type="button" value="1" @click="operation($event)" />
      <input type="button" value="2" @click="operation($event)" />
      <input type="button" value="3" @click="operation($event)" />
      <input type="button" class="operator" value="*" @click="operation($event)" />
      <input type="button" value="4" @click="operation($event)" />
      <input type="button" value="5" @click="operation($event)" />
      <input type="button" value="6" @click="operation($event)" />
      <input type="button" class="operator" value="+" @click="operation($event)" />
      <input type="button" value="7" @click="operation($event)" />
      <input type="button" value="8" @click="operation($event)" />
      <input type="button" value="9" @click="operation($event)" />
      <input type="button" class="operator" value="-" @click="operation($event)" />
      <input type="button" class="dot" value="." @click="operation($event)" />
      <input type="button" value="0" @click="operation($event)" />
      <input
          type="button"
          class="operator result"
          value="="
          @click="operation($event)"
      />
    </form>
  </div>
</template>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background-color: #ffffff;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  width: 100vw;
}

.calculator {
  width: 287px;
  border: 1px solid #333;
  background-color: #ccc;
  padding: 5px;
}

.calculator form {
  display: grid;
  grid-template-columns: repeat(4, 65px);
  grid-auto-rows: 65px;
  grid-gap: 5px;
}

.calculator form input {
  border: 2px solid #333;
  cursor: pointer;
  font-size: 19px;
}

.calculator form input:hover {
  box-shadow: 1px 1px 2px #333;
}

.calculator form .clear {
  background-color: #ed4848;
}

.calculator form .operator {
  background-color: orange;
}

.calculator form .dot {
  background-color: green;
}

.calculator form input[type='text'] {
  grid-column: span 4;
  text-align: right;
  padding: 0 10px;
}

.calculator form .clear {
  grid-column: span 3;
}

.calculator form .result {
  grid-column: span 2;
}
</style>
