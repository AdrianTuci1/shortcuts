# JavaScript Cheatsheet: Operatorii Mai Putin Cunoscuti

Acest document se concentreaza pe operatori si constructii apropiate de operatori care apar des in cod modern JavaScript si TypeScript.

## 1. `??` - Nullish Coalescing

Returneaza partea dreapta doar daca partea stanga este `null` sau `undefined`.

```js
const port = env.PORT ?? 3000;
```

### Diferenta fata de `||`

```js
0 || 10;   // 10
0 ?? 10;   // 0
"" || "x"; // "x"
"" ?? "x"; // ""
```

Foloseste `??` cand `0`, `false` sau `""` sunt valori valide.

## 2. `?.` - Optional Chaining

Evita erori la accesul pe proprietati care pot lipsi.

```js
user?.profile?.email
config?.services?.[0]
callback?.()
```

### Variante

- `obj?.prop`
- `obj?.[expr]`
- `fn?.()`

### Cand este bun

- obiecte partiale venite din API
- callback-uri optionale
- configuratii adanci

## 3. `??=` - Nullish Assignment

Asigneaza doar daca valoarea curenta este `null` sau `undefined`.

```js
settings.timeout ??= 5000;
```

Foarte bun pentru initializare non-destructiva.

## 4. `||=` si `&&=` - Logical Assignment

```js
options.cache ||= new Map();
feature.enabled &&= isAllowed();
```

### Inteles

- `a ||= b` inseamna: daca `a` este falsy, atribuie `b`
- `a &&= b` inseamna: daca `a` este truthy, atribuie `b`
- `a ??= b` inseamna: daca `a` este `null` sau `undefined`, atribuie `b`

### Atentie

`||=` poate suprascrie valori valide precum `0`, `false`, `""`.

## 5. `delete`

Sterge o proprietate dintr-un obiect.

```js
delete obj.temp;
```

### Important

- nu elibereaza "memoria" in stil manual
- nu este recomandat pe array-uri pentru a elimina elemente

```js
const arr = [10, 20, 30];
delete arr[1]; // lasa un hole
```

Pentru array-uri prefera:

- `splice`
- `filter`
- creare noua lista

## 6. `typeof`

```js
typeof 123;          // "number"
typeof "abc";        // "string"
typeof undefined;    // "undefined"
typeof null;         // "object"  <- capcana istorica
typeof (() => {});   // "function"
```

### Cand il folosesti

- guards
- cod defensiv
- validare rapida in runtime

## 7. `in`

Verifica daca o proprietate exista in obiect sau in lantul de prototipuri.

```js
"name" in user
0 in arr
```

### Diferenta fata de verificarea valorii

```js
user.name !== undefined
```

Aceasta verificare poate fi ambigua daca proprietatea exista, dar are chiar valoarea `undefined`.

## 8. `instanceof`

Verifica relatia cu un constructor sau o clasa.

```js
err instanceof Error
date instanceof Date
```

### Capcana

Poate da rezultate surprinzatoare intre realm-uri diferite, de exemplu iframe-uri.

## 9. `**` - Exponentiation

```js
2 ** 3; // 8
```

Mai lizibil decat `Math.pow`.

## 10. `void`

Evalueaza expresia si intoarce `undefined`.

```js
void doSideEffect();
```

### Unde apare

- cod functional
- IIFE-uri vechi
- supresie intentionata a valorii returnate

In proiecte moderne este rar, dar bine de recunoscut.

## 11. Comma Operator `,`

Evalueaza mai multe expresii si intoarce rezultatul ultimei.

```js
let x = (a++, a * 2);
```

Este valid, dar poate scadea claritatea codului. Apare mai ales in exemple compacte sau cod legacy.

## 12. `...` - Rest si Spread

Nu este operator clasic in toate sensurile, dar este esential in cod modern.

### Spread

```js
const merged = { ...defaults, ...overrides };
const arr2 = [...arr1, 99];
```

### Rest

```js
function sum(...nums) {
  return nums.reduce((a, b) => a + b, 0);
}
```

### Utilizari bune

- copiere superficiala
- combinare obiecte
- argumente variadice
- destructurare partiala

## 13. Bitwise operators

| Operator | Rol |
|---|---|
| `&` | AND pe biti |
| `|` | OR pe biti |
| `^` | XOR |
| `~` | NOT |
| `<<` | shift la stanga |
| `>>` | shift la dreapta cu semn |
| `>>>` | shift la dreapta fara semn |

### Cand sunt utile

- flag-uri si mask-uri
- optimizari low-level
- algoritmi pe biti
- hashing simplu

### Atentie

JavaScript converteste la integeri pe 32 de biti pentru aceste operatii.

## 14. Comparatii: `==`, `===`, `Object.is`

### Recomandare

Foloseste aproape mereu `===`.

### Diferente interesante

```js
NaN === NaN;          // false
Object.is(NaN, NaN);  // true

0 === -0;             // true
Object.is(0, -0);     // false
```

`Object.is` este util cand vrei semantica exacta.

## 15. `await`

Desi este un keyword, in practica functioneaza ca o piesa centrala in control-flow asincron.

```js
const data = await fetchJson(url);
```

### Capcane

- intr-o bucla, `await` secventializeaza daca nu construiesti mai intai promisiunile
- lipsa `try/catch` sau `Promise.allSettled` in scenarii distribuite

## 16. `yield` si `yield*`

Pentru generatori:

```js
function* ids() {
  yield 1;
  yield 2;
}
```

`yield*` deleaga altui generator sau iterabil.

## 17. `new.target`

Meta-proprietate utila in functii constructor sau clase.

```js
function Person() {
  if (!new.target) {
    throw new Error("Use new");
  }
}
```

## 18. Pattern-uri foarte utile in cod real

### Optional chaining + nullish coalescing

```js
const retries = config?.network?.retries ?? 3;
```

### Initializare eleganta

```js
state.map ??= new Map();
state.map.set(key, value);
```

### Callback optional

```js
onDone?.(result);
```

### Merge sigur de config

```js
const finalConfig = {
  ...defaults,
  ...userConfig,
  timeout: userConfig.timeout ?? defaults.timeout,
};
```

## 19. Precedenta si capcane

Nu combina `??` direct cu `||` sau `&&` fara paranteze.

```js
// gresit sau ambiguu
// a ?? b || c

// corect
(a ?? b) || c
a ?? (b || c)
```

## 20. Checklist rapid

- vrei fallback doar pentru `null` sau `undefined` -> `??`
- vrei acces sigur pe campuri adanci -> `?.`
- vrei initializare conditionata -> `??=`, `||=`, `&&=`
- vrei sa verifici existenta proprietatii -> `in`
- vrei sa verifici tipul constructorului -> `instanceof`
- vrei comparatie sigura -> `===` sau `Object.is`
- vrei operatie pe biti -> operatorii bitwise
