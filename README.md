## 과제 셀프회고

<details>
<summary>날짜별 진행과정들</summary>
<div markdown="1">

#### 11/09 홈페이지 UI생성 완료.
상품 리스트 조회 API를 호출후 HomePage에 넣었더니 `isLoading`에 따른 rendering이 제대로 일어나지 않았습니다.  

```javascript
// main.js
async function main() {
  const $root = document.querySelector("#root");
  $root.innerHTML = await HomePage(render);
}
```

```javascript
// HomePage.js
// TODO: 이렇게 되면 loading이 항상 false가 되지 않나?

const HomePage = async (render) => {
	let isLoading = true;
	const { products } = await getProducts();
	isLoading = false;
	
	return PageLayout({
		children: () => `
		<!-- 검색 및 필터 -->
		${SearchForm({ isLoading })}
		<!-- 상품 목록 -->
		${ProductList({ isLoading, products })}
		`,
	});

}
```

그래서 render를 시킬수 있는 함수를 만들어서 HomePage에 주입시켜주었습니다.

```javascript
// main.js
async function main() {
  const $root = document.querySelector("#root");
  const render = (HTML) => ($root.innerHTML = HTML);

  await HomePage(render);
}
```

```javascript
// HomePage.js
const HomePage = async (render) => {
	const homePage = ({ isLoading, products }) => {
		return PageLayout({
		children: () => /*html*/ `
		<!-- 검색 및 필터 -->
		${SearchForm({ isLoading })}
		<!-- 상품 목록 -->
		${ProductList({ isLoading, products })}
		`,
		});
	};
	
	
	render(homePage({ isLoading: true })); // 1) isLoading이 true일때 화면에 표시
	const { products } = await getProducts();
	render(homePage({ isLoading: false, products })); // 2) products 조회후 isLoading이 false일때 화면에 표시
};
```

#### 11/10 상태관리 로직 만들기
상태관리를 어떻게 할지를 고민인데 일단 러프하게 생각한다면 아래처럼 되지 않을까 싶습니다.
상태를 입력받고, 상태변경시엔 render가 되게하면 되지 않을까...?

```js
function setState(initState){
  let state = initState;
  
  setState (newState, render){
    state = newState;
    render()
  }
}


const HomePage = async (render) => {
  const [isLoading, setIsLoading] = setState(true);
  const { products } = await getProducts();

  function pageRender() {
    render(
      PageLayout({
        children: () => /*HTML*/ `
         <!-- 검색 및 필터 -->
        ${SearchForm({ isLoading: isLoading.get() })}
         <!-- 상품 목록 -->
        ${ProductList({ isLoading: isLoading.get(), products })}
       `,
      }),
    );
  }

  pageRender();
  setIsLoading(false, pageRender)
};
```
처음엔 react 함수를 비슷하게 만들어서 상태관리를 해보고자 이렇게 구성을 했는데 setIsLoading으로 상태를 변경해도 변경된 값이 render되지가 않았습니다.


알고 보니 isLoading값이 setState내부의 initState로 초기화된 상태 그대로 유지되어있기 때문에 이걸 setIsLoading으로 변경된 state를 가져오려면 getState()함수등으로 만들어서 호출당시의 state값을 가져와야 하는거였습니다.

```js
class State {
  constructor(initState) {
    this.state = initState;
  }

  set(newState, render) {
    this.state = newState;
    render();
  }
  get() {
    return this.state;
  }
}

const HomePage = async (render) => {
  const isLoading = new State(true);
  
  const { products } = await getProducts();

  function pageRender() {
    render(
      PageLayout({
        children: () => /*HTML*/ `
         <!-- 검색 및 필터 -->
        ${SearchForm({ isLoading: isLoading.get() })}
         <!-- 상품 목록 -->
        ${ProductList({ isLoading: isLoading.get(), products })}
       `,
      }),
    );
  }

  pageRender();
  isLoading.set(false, pageRender);
};

```

이후부터는 react와 비슷한 방식으로 구현을 진행했습니다.(상품수, 정렬, 검색)
addEventListener를 통해 필터나 검색의 수정이 있다면 getProductsData를 이용해서 리스트를 새롭게 조회하는 방식을 이용했습니다.

```js
const HomePage = async (render) => {
  const isLoading = new State(true);
  const products = new State([]);

  const limit = new State("20");
  const sort = new State("price_asc");

  const search = new State("");

// page render 함수
  function pageRender() {
    render(
      PageLayout({
        children: () => /*HTML*/ `
         <!-- 검색 및 필터 -->
        ${SearchForm({ isLoading: isLoading.get(), limit: limit.get(), sort: sort.get(), search: search.get() })}
         <!-- 상품 목록 -->
        ${ProductList({ isLoading: isLoading.get(), products: products.get() })}
       `,
      }),
    );
  }

// 상품리스트 조회함수
  const getProductsData = async (params) => {
    isLoading.set(true, pageRender);
    const productData = await getProducts(params);
    products.set(productData.products, pageRender);
    isLoading.set(false, pageRender);
  };

// 최초페이지 render
  pageRender();
  await getProductsData();

  document.addEventListener("change", (e) => {
    // 상품수
    if (e.target.id === "limit-select") {
      const value = e.target.value;

      getProductsData({ limit: value });
      limit.set(value, pageRender);
    }

    // 정렬
    if (e.target.id === "sort-select") {
      const value = e.target.value;

      getProductsData({ sort: value });
      sort.set(value, pageRender);
    }
  });

  // 검색
  addEventListener("keydown", (e) => {
    if (e.target.id === "search-input" && e.key === "Enter") {
      const value = e.target.value;
      getProductsData({ search: value });
      search.set(value, pageRender);
    }
  });
};
```

#### 11/11 장바구니 구현및 토스트 구현
토스트 구현을 위해서 toastStore을 만들어서 전역에서 상태관리를 했습니다.
장바구니 관리는 module로 분리해서 생성해주었습니다. 


#### 11/13
이때까지는 리스트 페이지 하나의 상태만 생각했는데, 장바구니는 모든 페이지에서 공통으로 사용되는 UI이기에 전역에서 관리해주면 좋을것 같았습니다. Main페이지에서 관리를 해주되 render가 될때 모달로 뜨는만큼 이게 render될때 다른 페이지까지 재랜더링 시키지 않기 위해 insertAdjacentHTML를 이용해 DOM에 직접 추가해 주었습니다.
장바구니와 동일하게 토스트 메세지의 경우도 모든 페이지에서 뜨는 역할이기에 모듈로 만들되 DOM을 조작해서 생성되고 사라질 수 있도록 만들어 주었습니다. 

</div>
</details>




### 기술적 성장

**상태관리 로직에 대한 고민**
이번 과제에서 중요한부분은 `어떻게 상태를 관리할 것인가?`이지 않을까 생각을 하며 과제를 진행했습니다. 
처음 작업을 진행할때는 `초기상태 -> 상태변경 -> 렌더` 이 방식으로 메인페이지의 상태가 변경되면 UI를 리랜더링 하는 방식으로 진행했습니다.
`HomePage`, `ProductPage` 이렇게 페이지는 두개가 있으며, 각 페이지에서 사용되는 이벤트들은 각 페이지에서 추가를 해주었습니다. 
React가 상태 처리를 알아서 해줬던만큼 이번 바닐라 JS에서는 상태가 변경될때 렌더링이 이루어지는 부분을 직접 관리해 주어야하는데 이부분에서 고민을 많이 했던 것 같습니다. 페이지별로 쪼개서 렌더링을 하기위해 초반에는 각 페이지별로 함수를 만들고 해당 함수에 render를 시킬수 있는 함수를 주입해 주었습니다. 

```js
async function main() {
  const $root = document.querySelector("#root");
  const render = (HTML) => ($root.innerHTML = layout({ children: () => HTML }));  

  const renderHome = () => await HomePage(render); // HOME
  const renderProduct = () => await ProductPage(render); // PRODUCT
  const renderNotFound = () => render(NotFoundPage()); //404
}
```
render 함수를 주입받았기에 각 함수내에서는 해당하는 페이지의 UI만 render시킬 수 있었습니다.

```js
const HomePage = async(render) => {
 // STATE
  const isLoading = new State(true);
 ...

  // HTML
  async function pageRender() {
  render(/*HTML*/ `
      <!-- 검색 및 필터 -->
     ${SearchForm(...)}
      <!-- 상품 목록 -->
     ${ProductList(...)}
    `);
  }

  // STATE UPDATE
  isLoading.set(false, pageRender)
  ...

}
```
처음엔 한 화면에 대해서만 상태를 관리했는데 장바구니, 토스트메세지 같은 기능들이 필요해지면서 전역에서 어떻게 하면 효율적으로 관리를 해줄 수 있을까?라는 고민을 가지게 되었습니다. 

전역에서 상태가 변경될때 HomePage전체를 다시 로딩을 하는건 효율적인 방식이 아니라 생각합니다. 그래서 상태가 적용된 HTML을 return으로 받아 HTML부분만 상태변경시 화면에 다시 그려질수 있도록 만들었습니다. 


```js
// HomePage.js

const HomePage = async(render) => {
 // STATE
  const isLoading = new State(true);
 ...

  // HTML
  async function pageRender() {
  render(/*HTML*/ `
      <!-- 검색 및 필터 -->
     ${SearchForm({isLoading: isLoading.get()})}
      <!-- 상품 목록 -->
     ${ProductList({isLoading:isLoading.get()})}
    `);
  }

  // STATE UPDATE
  isLoading.set(false, pageRender)
  ...

// 위의 HTML을 return해 줍니다.
return {pageRender}
}
```

```js
//main.js

async function main() {
  // 초기 상태 설정
    const renderHome = await HomePage(render, { showToast });

 // 이후 UI렌더링이 필요하다면 상태값이 적용된 HTML을 화면에 render
  const handleRoute = async( ) => {
    if (currentPath === "/") return renderHome.pageRender();
  }

  handleRoute()
  ...
}
```

만약 처음 방식처럼 HomePage()를 호출하는 방식으로 렌더링을 진행한다면 초기에 설정되어있던 isLoading상태들도 계속해서 초기화가 되면서 리렌더링이 일어날겁니다. renderHome.pageRender()를 사용하면 이미 상태가 적용된 HTML파일만 렌더링 시킬 수 있다 생각되어 이런 방식을 사용하게 되었습니다. 

이번 과제를 하면서 자바스크립트 코드인데도 리액트스러운 사고방식을 마치 기본동작처럼 여기고 있었다는걸 알게되었습니다.

```js
function Page(){
  const state = new State(1)

  const renderPage = ()=>{
    render(`<div>${state.get()}</div>)      
  }

 document.addEventListener("click", (e) => {
  state.set(2)
  renderPage() //<div>2</div>
 }
}
```
위의 Page가 동작하면 `<div>2</div>`가 렌더링 됩니다. 그런데 제가 마치 아래의 리액트 코드처럼 동작할거라 생각하고 있더라고요,,,
라이브러리나 프레임워크에서 작동되는 방식을 너무 기본이라 생각하고 여태까지 코드를 작성했던것 같습니다. 이번 과제를 하면서 리액트 개발자에서 기본언어인 자바스크립트의 동작방식에 대해 생각해볼수 있었던 것 같습니다. 

```js
function Page(){
  const [state, setState] = useState(1)

  document.addEventListener("click", (e) => {
  setState(2)
  console.log(state) //1
  } 
}
```
