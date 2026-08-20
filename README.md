<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MBTI로 브롤스타즈 캐릭터 찾기</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, "Malgun Gothic", sans-serif;
  background: #fff8df;
  color: #4f3b20;
}

.container {
  width: 92%;
  max-width: 900px;
  margin: auto;
  padding: 50px 0;
}

h1 {
  text-align: center;
  font-size: 42px;
  color: #6b4b24;
  margin-bottom: 10px;
}

.subtitle {
  text-align: center;
  font-size: 20px;
  line-height: 1.6;
  color: #8b6b3f;
  margin-bottom: 35px;
}

.card {
  background: #fffdf3;
  border: 3px solid #f2d77a;
  border-radius: 25px;
  padding: 30px;
  box-shadow: 0 10px 25px rgba(113, 82, 27, 0.1);
}

.question {
  text-align: center;
  font-size: 24px;
  font-weight: bold;
  margin-bottom: 25px;
}

.mbti-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
}

.mbti-button {
  padding: 18px 5px;
  border: 2px solid #f0d36a;
  border-radius: 15px;
  background: #fff4bd;
  color: #5f451f;
  font-size: 20px;
  font-weight: bold;
  cursor: pointer;
}

.mbti-button:hover {
  background: #ffe99a;
  transform: translateY(-2px);
}

#result {
  display: none;
  text-align: center;
}

.result-mbti {
  font-size: 32px;
  font-weight: bold;
  color: #68491e;
  margin-top: 8px;
}

.character-icon {
  font-size: 120px;
  margin: 20px;
}

.character-name {
  font-size: 46px;
  font-weight: bold;
  color: #d58b20;
  margin-bottom: 20px;
}

.reason {
  max-width: 650px;
  margin: auto;
  padding: 20px;
  background: #fff4c4;
  border-radius: 18px;
  font-size: 19px;
  line-height: 1.8;
}

.compatibility {
  display: inline-block;
  margin: 25px 0;
  padding: 15px 25px;
  background: #ffe6a0;
  border: 2px solid #edc85d;
  border-radius: 15px;
  font-size: 19px;
}

.compatibility strong {
  color: #b66d13;
}

.reset-button {
  display: block;
  margin: auto;
  padding: 15px 30px;
  border: none;
  border-radius: 15px;
  background: #e6b93e;
  color: white;
  font-size: 18px;
  font-weight: bold;
  cursor: pointer;
}

.reset-button:hover {
  background: #dcae32;
}

footer {
  text-align: center;
  margin-top: 25px;
  color: #a3885d;
}

@media (max-width: 650px) {

  h1 {
    font-size: 32px;
  }

  .mbti-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .character-name {
    font-size: 38px;
  }

  .character-icon {
    font-size: 100px;
  }

}
</style>
</head>

<body>

<div class="container">

<h1>⭐ MBTI로 브롤스타즈 찾기 ⭐</h1>

<p class="subtitle">
나의 MBTI와 가장 잘 어울리는 브롤스타즈 캐릭터는 누구일까?<br>
MBTI를 하나 골라보세요!
</p>

<div class="card">

<div id="selection">

<div class="question">
🎮 당신의 MBTI를 선택하세요
</div>

<div class="mbti-grid">

<button class="mbti-button" onclick="showCharacter('ISTJ')">ISTJ</button>
<button class="mbti-button" onclick="showCharacter('ISFJ')">ISFJ</button>
<button class="mbti-button" onclick="showCharacter('INFJ')">INFJ</button>
<button class="mbti-button" onclick="showCharacter('INTJ')">INTJ</button>

<button class="mbti-button" onclick="showCharacter('ISTP')">ISTP</button>
<button class="mbti-button" onclick="showCharacter('ISFP')">ISFP</button>
<button class="mbti-button" onclick="showCharacter('INFP')">INFP</button>
<button class="mbti-button" onclick="showCharacter('INTP')">INTP</button>

<button class="mbti-button" onclick="showCharacter('ESTP')">ESTP</button>
<button class="mbti-button" onclick="showCharacter('ESFP')">ESFP</button>
<button class="mbti-button" onclick="showCharacter('ENFP')">ENFP</button>
<button class="mbti-button" onclick="showCharacter('ENTP')">ENTP</button>

<button class="mbti-button" onclick="showCharacter('ESTJ')">ESTJ</button>
<button class="mbti-button" onclick="showCharacter('ESFJ')">ESFJ</button>
<button class="mbti-button" onclick="showCharacter('ENFJ')">ENFJ</button>
<button class="mbti-button" onclick="showCharacter('ENTJ')">ENTJ</button>

</div>
</div>


<div id="result">

<div>당신의 MBTI와 어울리는 브롤러</div>

<div class="result-mbti" id="resultMbti"></div>

<div class="character-icon" id="characterIcon"></div>

<div class="character-name" id="characterName"></div>

<div class="reason" id="characterReason"></div>

<div class="compatibility">
💛 잘 맞는 MBTI :
<strong id="compatibleMbti"></strong>
</div>

<button class="reset-button" onclick="resetGame()">
↩ 다시 고르기
</button>

</div>

</div>

<footer>
브롤스타즈 캐릭터와 MBTI를 재미로 연결해 본 미니 테스트입니다 😊
</footer>

</div>


<script>

const characterData = {

ISTJ: {
character: "8비트",
icon: "🕹️",
reason:
"차분하고 꼼꼼하며 자신이 맡은 역할을 확실하게 해내는 타입이에요.<br>" +
"안정적으로 팀을 지원하는 8비트와 잘 어울려요.",
compatible: "ESFP"
},

ISFJ: {
character: "포코",
icon: "🎸",
reason:
"주변 사람을 잘 챙기고 다른 사람에게 도움을 주는 것을 좋아하는 타입이에요.<br>" +
"팀원들을 든든하게 도와주는 포코와 잘 어울려요.",
compatible: "ESTP"
},

INFJ: {
character: "샌디",
icon: "😴",
reason:
"조용하고 깊이 생각하며 자신만의 세계를 중요하게 생각하는 타입이에요.<br>" +
"차분하면서도 특별한 능력을 가진 샌디와 잘 어울려요.",
compatible: "ENFP"
},

INTJ: {
character: "리코",
icon: "🤖",
reason:
"논리적으로 생각하고 상황을 분석해서 효율적인 방법을 찾는 타입이에요.<br>" +
"정확한 공격과 전략적인 플레이가 특징인 리코와 잘 어울려요.",
compatible: "ENFP"
},

ISTP: {
character: "콜트",
icon: "🔫",
reason:
"혼자서도 문제를 해결하고 순간적인 판단과 실력을 중요하게 생각하는 타입이에요.<br>" +
"정확한 조작과 자신감 있는 플레이를 보여주는 콜트와 잘 어울려요.",
compatible: "ESFJ"
},

ISFP: {
character: "에드거",
icon: "🧣",
reason:
"자유로운 것을 좋아하고 자신의 방식대로 행동하는 타입이에요.<br>" +
"혼자서 빠르게 움직이며 기회를 노리는 에드거와 잘 어울려요.",
compatible: "ESTJ"
},

INFP: {
character: "바이런",
icon: "🧪",
reason:
"자신만의 생각과 가치관이 뚜렷하고 조용하지만 특별한 매력이 있는 타입이에요.<br>" +
"독특한 방식으로 팀에 도움을 주는 바이런과 잘 어울려요.",
compatible: "ENFJ"
},

INTP: {
character: "그레이",
icon: "🎩",
reason:
"새로운 방법을 생각하고 복잡한 상황을 분석하는 것을 좋아하는 타입이에요.<br>" +
"공간을 활용한 독특한 플레이가 가능한 그레이와 잘 어울려요.",
compatible: "ENTJ"
},

ESTP: {
character: "불",
icon: "💥",
reason:
"겁이 없고 행동력이 뛰어나며 직접 움직이면서 문제를 해결하는 타입이에요.<br>" +
"거침없이 돌진하는 불과 잘 어울려요.",
compatible: "ISFJ"
},

ESFP: {
character: "쉘리",
icon: "💜",
reason:
"활발하고 자신감이 넘치며 재미있는 상황을 좋아하는 타입이에요.<br>" +
"시원시원하고 강력한 공격을 보여주는 쉘리와 잘 어울려요.",
compatible: "ISTJ"
},

ENFP: {
character: "맥스",
icon: "⚡",
reason:
"에너지가 넘치고 새로운 것을 좋아하며 빠르게 움직이는 타입이에요.<br>" +
"엄청난 속도와 활발한 분위기의 맥스와 잘 어울려요.",
compatible: "INFJ"
},

ENTP: {
character: "그롬",
icon: "💣",
reason:
"장난기가 많고 예상하지 못한 아이디어를 떠올리는 것을 좋아하는 타입이에요.<br>" +
"독특하고 변칙적인 공격을 하는 그롬과 잘 어울려요.",
compatible: "INTJ"
},

ESTJ: {
character: "제시",
icon: "🔧",
reason:
"목표를 세우고 체계적으로 행동하며 팀을 이끄는 것을 좋아하는 타입이에요.<br>" +
"포탑을 활용해 전장을 관리하는 제시와 잘 어울려요.",
compatible: "ISFP"
},

ESFJ: {
character: "팸",
icon: "❤️",
reason:
"사람들을 챙기는 것을 좋아하고 팀워크를 중요하게 생각하는 타입이에요.<br>" +
"팀원들을 보호하고 회복시켜 주는 팸과 잘 어울려요.",
compatible: "ISTP"
},

ENFJ: {
character: "바이런",
icon: "🧪",
reason:
"사람들을 도와주고 팀의 분위기를 이끌어가는 것을 좋아하는 타입이에요.<br>" +
"공격과 지원을 모두 활용하는 바이런과 잘 어울려요.",
compatible: "INFP"
},

ENTJ: {
character: "샘",
icon: "🥊",
reason:
"목표가 확실하고 자신감이 강하며 앞장서서 행동하는 리더형 타입이에요.<br>" +
"강력한 힘과 적극적인 플레이를 보여주는 샘과 잘 어울려요.",
compatible: "INTP"
}

};


function showCharacter(mbti) {

const data = characterData[mbti];

document.getElementById("selection").style.display = "none";

document.getElementById("result").style.display = "block";

document.getElementById("resultMbti").textContent = mbti;

document.getElementById("characterIcon").textContent = data.icon;

document.getElementById("characterName").textContent = data.character;

document.getElementById("characterReason").innerHTML = data.reason;

document.getElementById("compatibleMbti").textContent =
data.compatible;

}


function resetGame() {

document.getElementById("result").style.display = "none";

document.getElementById("selection").style.display = "block";

}

</script>

</body>
</html>
