# Jquery Implementation 
```javascript
const jquery = document.createElement('script');
jquery.src = "https://code.jquery.com/jquery-3.6.0.slim.js";
document.head.appendChild(jquery);
```

# Submit Click
```javascript
const _ = ``
document.querySelector(_).dispatchEvent(new Event('input', { bubbles: true }));
document.querySelector(_).dispatchEvent(new Event('keyup'));
document.querySelector(_).dispatchEvent(new Event('blur'));
document.querySelector(_).dispatchEvent(new Event('focus'));
document.querySelector(_).dispatchEvent(new Event('change'));
document.querySelector(``).click()
```