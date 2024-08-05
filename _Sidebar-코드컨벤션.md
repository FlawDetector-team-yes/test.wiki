## ☑️ 코드 컨벤션

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/f41e5f5b-100d-4dff-a83a-2cffb7fa7081/44c59265-3a04-4d2d-8875-2ddd2696588f/Untitled.png)

<aside>
<img src="https://cdn-icons-png.flaticon.com/512/7350/7350737.png" alt="https://cdn-icons-png.flaticon.com/512/7350/7350737.png" width="40px" /> **문자열을 처리할 때는 쌍따옴표를 사용하도록 합니다.**

</aside>

<aside>
<img src="https://cdn-icons-png.flaticon.com/512/7500/7500264.png" alt="https://cdn-icons-png.flaticon.com/512/7500/7500264.png" width="40px" /> **문장이 종료될 때는 세미콜론을 붙여줍니다.**

</aside>

<aside>
🐫 **함수명, 변수명은 카멜케이스로 작성합니다. 
컴포넌트는 파스칼케이스로 작성합니다.**

</aside>

<aside>
📁 **폴더명은 스네이크 케이스로 작성합니다.
폴더 구조는 src/feature/… 로 작성합니다.**

</aside>

<aside>
☝ **가독성을 위해 한 줄에 하나의 문장만 작성합니다.**

</aside>

<aside>
<img src="https://cdn-icons-png.flaticon.com/512/3602/3602241.png" alt="https://cdn-icons-png.flaticon.com/512/3602/3602241.png" width="40px" /> **주석은 설명하려는 구문에 맞춰 들여쓰기 합니다.**

- 사진 참고 (Doxygen Documentation Generator)
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/f41e5f5b-100d-4dff-a83a-2cffb7fa7081/4ba6951d-85dc-412b-a6f8-0b7eae63e358/Untitled.png)
    
- 코드 참고 (Doxygen Documentation Generator)
    
    ```tsx
    /**
     * 지정된 매개변수를 기반으로 '상품 목록'을 검색 후 데이터를 가져오는 API 함수입니다.
     *
     * @param {number} perPage - 페이지당 표시할 상품 수입니다.
     * @param {number} page - 검색할 페이지 번호입니다.
     * @param {string} vendorId - Optional, 제조사 ID 식별자를 지정하여 제조사별로 필터링할 수 있습니다.
     * @param {string} category - Optional, 카테고리 식별자를 지정하여 카테고리별로 필터링할 수 있습니다.
     * @param {string} sort - Optional, 상품 목록을 정렬하는 데 사용됩니다.
     *
     * @returns {Promise<ProductResponse>} - 상품 목록을 담은 ProductResponse를 반환하는 Promise입니다.
     */
    export async function getProductList(
      perPage: number,
      page: number,
      vendorId?: string,
      category?: string,
      sort?: string,
    ): Promise<ProductResponse> {
      ...
      const response = await fetchWithAuth(
        `/customers/products?perPage=${perPage}&start=${page}${
          vendorId ? `&vendorId=${vendorId}` : ''
        }${categorize()}${sort ? `&sort=${sort}` : ''}`,
        requestOptions,
      );
    
      return response.json();
    }
    ```
    

```jsx
// Good
function someFunction() {
  ...

  // statement에 관한 주석
  statements
}
```

</aside>

<aside>
<img src="https://cdn-icons-png.flaticon.com/512/3978/3978575.png" alt="https://cdn-icons-png.flaticon.com/512/3978/3978575.png" width="40px" /> **연산자 사이에는 공백을 추가하여 가독성을 높입니다.**

```jsx
a+b+c+d // bad
a + b + c + d // good
```

</aside>

<aside>
☝ **콤마 다음에 값이 올 경우 공백을 추가하여 가독성을 높입니다.**

```jsx
var arr = [1,2,3,4]; //bad
var arr = [1, 2, 3, 4]; //good
```

</aside>

<aside>
🔠 컴포넌트명의 맨 앞글자는 **대문자**로 합니다. (파스칼 케이스)

컴포넌트명을 제외한 함수는 **함수 표현식**을 사용합니다. (카멜 케이스) 

```jsx
function Component(){};
const func = () => {};
const renderUserId  = "";
```

</aside>

<aside>
💡 TailwindCSS 컨벤션은 (prettier-plugin-tailwindcss, Headwind - 고민중)를 따릅니다.
https://github.com/tailwindlabs/prettier-plugin-tailwindcss

- 사진 참고
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/f41e5f5b-100d-4dff-a83a-2cffb7fa7081/202329ce-e8c7-41db-9ee5-84e58137e2b7/Untitled.png)
    
</aside>

---

### ☑️ 코드 컨벤션이 필요한 이유

- 팀원끼리 코드를 공유하기 때문에 일관성있는 코드를 작성하면 서로 이해하기 쉽다.
- 나중에 입사 지원 시 프로젝트를 하며 코드 컨벤션을 만들어 진행했다고 하면 협업 면에서 유리하게 작용할 수 있다.

### 참고

[[코딩컨벤션](https://ui.toast.com/fe-guide/ko_CODING-CONVENTION)](https://ui.toast.com/fe-guide/ko_CODING-CONVENTION)