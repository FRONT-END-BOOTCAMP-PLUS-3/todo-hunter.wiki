### ✅ domain : 데이터와 관련된 값들이 들어가는 영역
- **Repository Interface**
    - 폴더 명: Repositories
    - 파일 명: I + [name] + Repository
    `예)IUserRepository.ts `
    
***

### ✅ Infrastructure : 계층 외부에 있는 것들을 모아두는 영역
- **Repositories**
    - 폴더 명: Repositories
    - 파일 명: Pri(DB약어)+ [name] + Repository 
    `예) PriUserRepository.ts`
***
### ✅ Application : 서비스 로직이 들어가는 영역

- **UseCase**
    - 폴더 명 : usecases
    - 파일 명: [name]Usecase `예) SignUpUseCase.ts` => 파스칼 케이스
    - 내부 클래스 선언: [name]Usecase `예) SignUpUseCase.ts` => 파스칼 케이스
```
export class SignUpUseCase {...
}
```
2. **DTO**
    - 폴더 명: dtos
    - 파일 명 : [name]DTO `예) UserUpdateDTO.ts` => 파스칼 케이스
    - 내부 키값 선언: ⚠️ 카멜케이스  
```
export interface UserUpdateDto {
    userId: string;
    field: keyof UserData;
    newValue: string;
  };
```
3. **UseCase Interface**
    - 폴더 명 : interfaces
    - 파일 명 : I + [name] + Usecase `예) ISendEmailUseCase`
    - 내부 인터페이스 선언: ⚠️ 파스칼 케이스  
```
export interface ISendEmailUseCase {
    execute(to: string, verificationCode: string): Promise<void>;
}
```

***
### ✅ Adepters

> api 요청 시 routing 을 받을 controller

폴더 구조 

- api/호출할 컨트롤러/호출 내용

파일 명: route.ts

## NEXT.JS folder

> APP을 루트 디렉토리로 지정