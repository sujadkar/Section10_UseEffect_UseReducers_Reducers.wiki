**UseEffect** : 
**Data fetching (from the backend), setting up a subscription, and manually changing the DOM in React components are all examples of side effects**. Whether or not you’re used to calling these operations “side effects” (or just “effects”), you’ve likely performed them in your components before.

**What does useEffect do?** By using this Hook, you tell React that your component needs to do something after render. React will remember the function you passed (we’ll refer to it as our “effect”), and call it later after performing the DOM updates. In this effect, we set the document title, but we could also perform data fetching or call some other imperative API.

**Does useEffect run after every render?** Yes! By default, it runs both after the first render and after every update.

Syntax : 
useEffect(() => {
      code...
    return() => {
        code to cleanup
    }; 
},[dependencies]);


If we have not given dependencies then useEffect runs after every render. If we provide dependencies then useEffect will run when there is a change in dependencies.

Example : 

![image](https://user-images.githubusercontent.com/16307466/210540934-7865dde7-ca06-4b43-b4e3-fa68e5250393.png)

___________________________________________________________________________________________________________________________________________________

**UseReducer** 
An alternative to useState. Accepts a reducer of type (state, action) => newState, and returns the current state paired with a dispatch method.

Syntax : const [state, dispatch] = useReducer(reducer, initialArg, init);

useReducer is usually preferable to useState when **you have complex state logic that involves multiple sub-values or when the next state depends on the previous one**. useReducer also lets you optimize performance for components that trigger deep updates because you can pass dispatch down instead of callbacks.

Example : 
Declare reducer :

![image](https://user-images.githubusercontent.com/16307466/210554507-a778a3fa-874c-4a73-b1e9-dd2fe03af0b1.png)

Functions : 

![image](https://user-images.githubusercontent.com/16307466/210554661-17d65ccc-48b6-48c8-9eba-66087f2d067c.png)

Call reducer function as shown in the following image : 

![image](https://user-images.githubusercontent.com/16307466/210554819-51e11835-a570-416e-b51f-31085f4105ff.png)


**useState VS useReducer**

![image](https://user-images.githubusercontent.com/16307466/210555973-81f639c6-1282-496c-b583-946a2a9b3d09.png)



React will Re-Evaluate components when there is a change in State, Props, and Context.  It performs diff with Real DOM and React DOM and adds changes in DOM.

**useCallback** :- To optimize React components' rendering, we should use a useCallback hook. It will cache function that we pass to this hook and it also takes a dependency. It either returns the cache function or the currently given function.  

Syntax:

`const memoizedCallback = useCallback(`
  `() => {`
    `doSomething(a, b);`
  `},`
  `[a, b],`
`);`

Here doSomething method will be cached in React memory. It will not reevaluate each time.
useCallback(fn, deps) is equivalent to useMemo(() => fn, deps).

Note: Every value used inside dependencies should be referred in dependencies.

As Javascript uses Closures i.e Function is remembered in memory.so here we must provide dependencies. If dependencies are not provided then the function will never re-evaluate.

**Closures in JS**

`**   var sum = function(a){**`
            `**console.log("sum function a " + a);**`
            `**var c = 10;**`
            `**return function(b){**`
                `**return a+b+c;**`
            `**}**`

           `**}**`
           
           `**var storage = sum(5);**`
           `**console.log(storage(100));**`


Here, the sum is a function containing anonymous function which returns sum of a,b,c. Storage is variable having reference of sum(5). When we call storage(100) it will return 115.


`**        var sum = function(a,b,c){**`
            `**console.log("sum function a " + a);**`
            `**var c = 10;**`
            `**return {**`
                `**getSumTwo:function(){**`
                `**return a+b;**`
                `**},**`
                `**getSumThree:function(){**`
                `**return a+b+c;**`
                `**}**`
            `**}**`
           `**}**`
           
           `**var storage = sum(3,5,8);**`
           `**console.log(storage.getSumTwo());**`
           `**console.log(storage.getSumThree());**`

           `**var storage1 = sum(5,5,8);**`
           `**console.log(storage1.getSumTwo());**`
           `**console.log(storage1.getSumThree());**`

