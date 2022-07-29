## 마크업 문법 연습
본문

* 리스트1
* 리스트2

> 인용

```
public class OthersOOP {

	public static void main(String[] args) {
		
		System.out.println(Math.PI);
		System.out.println(Math.floor(1.8));

	}

}
```

줄바꾸기는 엔터 두번 **강조**

하이퍼링크는 [이름](링크주소, 부연설명)    이미지 첨부는 !이미지링크

구분선
---


> 이클립스와 깃허브 연동 및 활용법
* 깃허브

new repository로 프로젝트 저장소 생성

* 자바

-1 프로젝트 우클릭 -> team -> share project -> create 항목 체크하고 create repository 클릭으로 생성

-2 프로젝트 우클릭 -> team -> commit(내가 만들었던 저장소에 소스코드를 저장하는 것)에서 staged changes로 끌어당기고 첫 커밋 

-3 프로젝트 우클릭 -> team -> push branch 'master' -> URI를 깃허브에서 만들었던 저장소로 복붙
   -> 유저 아이디, 토큰(깃허브 설정에서 토큰 가져와야함)입력 (재입력 자동하려면 store in Secure store 항목 체크)

-4 연동이 완료되었고 이제부터는 소스가 변동될 때마다 commit에서 staged changes로 끌어당기고 commit and push로 업데이트하면 된다.



> 입력 scanner
```
- 정수 입력
Scanner input_menu = new Scanner(System.in);  

int menu = input_menu.nextInt();

- 문자열 입력
Scanner a_input = new Scanner(System.in);

String a = a_input.next();

```

> 배열
```
- 생성

 int menu1_result[] = new int[9];

- 저장
for(int i=0; i<menu1_result.length; i++) {  
         menu1_result[i] = (i+1) * menu1_number99;	
				   }

- 출력
 for(int i=0; i<menu1_result.length; i++) { 
	System.out.println(menu1_result[i]);
				   }
```
