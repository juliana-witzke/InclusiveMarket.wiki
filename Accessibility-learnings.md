(IN PROGRESS)

# Focus
When opening an [dialog](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/examples/dialog/), we should move the focus to either the first link or the close button.

Handling focus on React:
We you want to handle focus on a component but the component doesn’t have all the necessary information to decide when to actually focus (only it’s parent knows). This brings a problem: how can we pass a reference of the component we want to handle the focus to it’s parent (the one that will decide when this action should happen)?

Two of the components we have on the homepage are the Header and the CartSidebar (modal). We can open the sidebar by clicking on a button on the header and we can close the sidebar when clicking on the X button. As previously mentioned, a good accessibility practice is focusing on the close button as the modal opens (in our case, there was not another button that should be focused). 

That means that the parent component (Home) has the required information to allow us to focus inside it’s children (CartSidebar).