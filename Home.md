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





