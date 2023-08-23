## ✏ 개요  
>사이트에 접속했을 때 첫 화면이자, 준비된 모든 서비스에 접근할 수 있는 허브 역할의 페이지입니다.  
  


***
 
## 📷&nbsp;메인 페이지 화면

<details>
<summary>이미지 보기</summary>

<br>

![mainpage](https://github.com/ha-neu1/DBOLeague/assets/122972729/a5d47418-cfa1-403e-842d-77279d9972cc)

</details>
<hr>

## ✔️ 주요 기능 소개
### 🔷 &nbsp;Session 유무에 따라서 Header 정보 변경
+ 로그인 이전에는 로그인 / 회원가입 출력. 로그인 상태에는 Session의 Nickname을 가져와서 환영합니다, OOO님. / 마이페이지 / 로그아웃 출력.
+ 로그인 / 회원 가입 클릭 시 각각의 Login, Signin Page로 이동. 마이페이지 클릭 시 Mypage로 이동.
+ 로그아웃 클릭 시 로그인 전 MainPage로 이동.



### 💻 &nbsp;code
<details>
  <summary>DBOMain.jsp</summary>
  
  ```java
  <header>
    <div class="header-content">
		<c:choose>
		    <c:when test="${not empty loginNick}">
		        <div class="user-info font-M">
		             환영합니다, ${loginNick}님. / <a href="mypage"> 마이페이지 </a> &nbsp;/ <a href="/mainlogout"> 로그아웃 </a>
		        </div>
		    </c:when>
		    <c:otherwise>
		        <div class="user-info font-M">
		            <a href="/login" class="cursorPointer">로그인</a> &nbsp;/ <a href="/join" class="cursorPointer">회원가입</a>
		        </div>
		    </c:otherwise>
		</c:choose>
    </div>
  </header>
  ```
</details>

<br>

### 🔷 &nbsp;Start 버튼 클릭 시 게임 모드 선택 가능
+ DB에 ID당 게임 결과가 반영되는 랭킹게임 / 반영이 되지 않는 일반게임 선택창 출력.
+ 로그인하지 않은 경우 랭킹게임 클릭 시 접근 불가, 경고창 출력.
+ 일반게임은 로그인하지 않아도 플레이 가능함.

### 💻 &nbsp;code
<details>
  <summary>DBOMain.jsp</summary>
  
  ```java
<div id="modal" class="modal">
	<div class="close-modal">
		<img src="/img/xbutton.png" class="cursorPointer">
	</div>
	<div class="modal-content">
		<div class="rankgamebtn">
			<div class="rankimage">
				<a href="/game?mode=rank" class="cursorPointer" id="rankLinkImage">
					<img src="/img/modal-button.png/" class="cursorPointer">
				</a>
			</div>
			<div class="ranktext cursorPointer" >
				<a href="/game?mode=rank" class="cursorPointer" id="rankLinkText">
					랭킹게임
				</a>
			</div>
		</div>
		<div class="normalgamebtn">
			<a href = "/game">
				<div class="normalimage">
					<img src="/img/modal-button.png/" class="cursorPointer">
				</div>
				<div class="normaltext cursorPointer">일반게임</div>
			</a>
		</div>
	</div>
</div>
  ```
</details>

### 📷 &nbsp;View

<details>
<summary>이미지 보기</summary>

<br>

![gamemain](https://github.com/ha-neu1/DBOLeague/assets/122972729/53c90cd5-feca-4106-990b-862150283e6e)

</details>

<br>

### 🔷 &nbsp; 게임 설명란 출력
+ Howto 버튼 클릭 시, 게임 설명 Modal 출력.
+ Modal 우측 상단의 X Button을 클릭하여 창 끄기.

### 💻 &nbsp;code
<details>
  <summary>DBOMain.jsp</summary>
  
  ```java
	    	<div id="modal2" class="modal2">
	    		<div class="close-modal2">
			      	<img src="/img/xbutton.png" class="cursorPointer">
			    </div>
			    <div class="modal2-content">
					<div class="howtotitle">게임설명</div>
					<div class="howtotext">DBO League는 임의로 주어진 4자리 숫자의 각각의 수와 위치를 모두 맞추는 게임입니다.
					<br><br>이닝 당 한번 씩 4자리 수를 입력하여 주어진 수와 비교하여 다음과 같은 결과를 얻을 수 있습니다.<br><br>
					&nbsp;&nbsp;&nbsp;- 볼 : 숫자는 맞지만 위치가 틀렸습니다.<br>
					&nbsp;&nbsp;&nbsp;- 스트라이크 : 숫자와 위치가 모두 일치합니다.<br>
					&nbsp;&nbsp;&nbsp;- 아웃 : 숫자와 위치 모두 틀렸습니다.
					<br><br>한 게임 당 총 9이닝을 진행하며, 그 안에 주어진 숫자를 유추하면 당신의 승리입니다!</div>
			    </div>
	  		</div>
  ```
</details>

### 📷 &nbsp;View

<details>
<summary>이미지 보기</summary>

<br>

![howtomain](https://github.com/ha-neu1/DBOLeague/assets/122972729/039e4137-b321-471d-be2d-86f570e4ac57)

</details>
<hr>

## ✔️ 메인 페이지 구성