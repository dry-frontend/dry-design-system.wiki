### 기본스택

- ✅ React v17
- ✅ TypeScript 4.9
- ✅ Node 18

### 패키지 관리

- pnpm
    - 설치 속도가 빠름
    - 디스크 공간 절약(작은 프로젝트라서 필요가 없을 수도)
    - 여러 패키지를 동시에 설치할 수 있음
- yarn2
    - 반대하는 이유
        - zero-install을 시행하는 순간, 불필요한 파일들이 diff에 찍힐 수 있음 → 코드리뷰에 방해
        - 하지만 zero-install을 하지 않으면 쓸 가치가 있을까?라는 의문이 듬

### 레포관리 형식

- ✅ monorepo with pnpm
    - 다른 모노레포 관리 툴까지 다루기에는 시간적인 여유가 없고, 공부해야하는 양이 많음.
    - 점진적 업그레이드 가능 (maybe terborepo)
    - 왜 폴리레포가 아니라 모노레포인가?
        - 하나의 디자인시스템을 현재는 분리해서 사용하고 있지만, 점진적으로 공통 컴포넌트를 빼와서 NextStep Desing System을 구축했으면 좋겠음.
        - A monorepo is a single repository containing multiple distinct projects, with well-defined relationships.
        - 

### 코딩 켄벤션

- eslint, prettier custom하기

### 빌드 도구

- vite

### CSS 프레임워크

- CSS-in-JS

### 문서화

- ✅ Storybook v6
- PR에서 storybook 내용을 미리 볼 수 있는 방법도 연동하면 좋을 듯

### 테스트

- 시각적 회귀 테스트 툴, 아직 필요하지 않을 수도