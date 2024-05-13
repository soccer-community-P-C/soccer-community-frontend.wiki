
## Prettier

```json
{
  "printWidth": 100,
  "tabWidth": 2,
  "useTabs": false,
  "semi": true,
  "singleQuote": true,
  "trailingComma": "all",
  "bracketSpacing": true,
  "arrowParens": "always",
  "endOfLine": "auto"
}
```

## ESLint

### extend

```json
  "extends": [
    "eslint:recommended",
    "plugin:react/recommended",
    "plugin:@typescript-eslint/recommended",
    "next/core-web-vitals",
    "plugin:prettier/recommended"
  ],
```

```json
"react/button-has-type": "error", // 버튼에 type 속성 사용
"react/no-unused-prop-types": "error", // 모든 props를 사용
"react/jsx-pascal-case": "error", // jsx 파스칼 케이스
"react/jsx-no-script-url": "error", // 'javascript:' url 사용 X
"react/no-children-prop": "error", // children을 prop으로 사용 X
"react/no-danger": "error", // dangerouslySetInnerHTML 사용 X
"react/no-danger-with-children": "error", // dangerouslySetInnerHTML와 children 동시에 사용 X
"react/no-unstable-nested-components": ["error", { allowAsProps: true }], // 컴포넌트 내에서 컴포넌트 생성 안됨.
"react/jsx-fragments": "error", // React.fragment 대신 빈태그 사용
"react/destructuring-assignment": [
// 항상 구조분해 사용
"error",
"always",
{ destructureInSignature: "always" }, // 함수의 인자 부분에서 구조분해 사용
],
"react/jsx-no-leaked-render": ["error", { validStrategies: ["ternary"] }], // 조건부 렌더링 시 삼항 연산자 사용 (boolean값 사용할 시 and, or 사용할 수 있게도 가능)
"react/jsx-max-depth": ["error", { max: 5 }], // jsx의 깊이 5까지
"react/jsx-key": [ // key에 대한 검사
"error",
{
checkFragmentShorthand: true, // 빈 태그 검사
checkKeyMustBeforeSpread: true, // key 이후에 spread문법
warnOnDuplicates: true, // key 중복 확인
},
],
"react/jsx-no-useless-fragment": "warn", // 불필요 빈태그 X
"react/jsx-curly-brace-presence": "warn", // 불필요 중괄호 X
"react/display-name": "warn", // display name 사용
"react/self-closing-comp": "warn", // 빈 컴포넌트는 <Comp />와 같이 self closing
"react/jsx-sort-props": "warn", // props를 알파벳 순으로 정렬
"react/react-in-jsx-scope": "off", // jsx에서 import React X
"react/jsx-one-expression-per-line": "off", // 한 줄에 한 컴포넌트 X
"react/prop-types": "off", // props 타입 정의에 없는 prop 사용 (ts로 처리 가능)
```