# Jquery Implementation 
```javascript
const jquery = document.createElement('script');
jquery.src = "https://code.jquery.com/jquery-3.6.0.slim.js";
document.head.appendChild(jquery);
```

# Submit Click with bubbles
```javascript
// DOM
const _ = ``
document.querySelector(_).dispatchEvent(new Event('input', { bubbles: true }));
document.querySelector(_).dispatchEvent(new Event('keyup'));
document.querySelector(_).dispatchEvent(new Event('blur'));
document.querySelector(_).dispatchEvent(new Event('focus'));
document.querySelector(_).dispatchEvent(new Event('change'));
document.querySelector(``).click()

// jQuery 
$('.app-entries-cart-containers-CouponInput-CouponInput_coupon_2YApI [type="text"]').change().blur().keyup().focus(); 
$('span:contains(Apply)').click();
```

# setTimeouts
```javascript
setTimeout(() => {
  $(``).click();
}, 500)
```
# onClick Detection
```javascript
// Default
$(`button`).on('click', () => {
  console.log("%c[Event] %cClick success", [ "color: #c549d4" ].join(";"), [ "color: #fff" ].join(";"));
  console.debug("%c[Event] %cClick success", [ "color: #c549d4" ].join(";"), [ "color: #fff" ].join(";"));
  throw("THROW SUBMIT CLICK")
});

// Drupal
jQuery(`[value="Add"]`).mousedown()

// Others 
$('input[data-drupal-selector="edit-submit"]').on('click.dialog', () => {
     console.log("%c[Event] %cClick success", [ "color: #c549d4" ].join(";"), [ "color: #fff" ].join(";"));
});

const onClick = () => {
    // do what you want
   console.log("%c[Event] %cClick success", [ "color: #c549d4" ].join(";"), [ "color: #fff" ].join(";"));
    // remove event
    document.removeEventListener('click', onClick);
  };
  // add event
  document.addEventListener('click', onClick);

$('input[data-drupal-selector="billwerk-checkout-form"]').on(onClick, () => {
     console.log("%c[Trigger] %cClick success", [ "color: #c549d4" ].join(";"), [ "color: #fff" ].join(";"));
})

const onClick = () => {
    console.log("%c[Trigger] %cClick success", [ "color: #c549d4" ].join(";"), [ "color: #fff" ].join(";"));
    document.removeEventListener('click', onClick);
};
document.addEventListener('click', onClick);

$('input[data-drupal-selector="billwerk-checkout-form"]').on(onClick)
```

# Fetch return back to current page
```javascript
// For Submit to Next Page
var url = window.location.href;
var cartURL = /barnes4wd\.com\/view_cart\.asp/g.test(url)
var params;
if (cartURL) {
    var data = "promo=code";
    $(".cart-item").each(function (index) {
        data += `&qty${index}=${$(`[name="qty${index}"]`).val()}`
        data += `&colid${index}=${$(`[name="colid${index}"]`).val()}`
    });

    data += `&coupon_code=${$("#coupon_code").val()}`

    fetch(`${window.location.origin}/recalculate.asp`, {
            "headers": {
                "accept": "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9",
                "accept-language": "en-US,en;q=0.9",
                "cache-control": "max-age=0",
                "content-type": "application/x-www-form-urlencoded",
                "sec-ch-ua-mobile": "?0",
                "sec-fetch-dest": "document",
                "sec-fetch-mode": "navigate",
                "sec-fetch-site": "same-origin",
                "sec-fetch-user": "?1",
                "upgrade-insecure-requests": "1"
            },
            "referrer": `${window.location.href}/view_cart.asp`,
            "referrerPolicy": "strict-origin-when-cross-origin",
            "body": data,
            "method": "POST",
            "mode": "cors",
            "credentials": "include"
        }).then(res => window.location.reload())
        .catch(err => {})
} else {
    $(`#apply-coupon button.btn.btn-default`).click();
}

// Remove code
document.querySelector(`.remove-promo`).click()
```

# Apply with Modal show
```javascript
try {
  const _ = `#couponcode, [name="redeemableCode"]`
  document.querySelector(_).dispatchEvent(new Event('input', { bubbles: true }));
  document.querySelector(_).dispatchEvent(new Event('keyup'));
  document.querySelector(_).dispatchEvent(new Event('blur'));
  document.querySelector(_).dispatchEvent(new Event('focus'));
} catch (__) {}

document.querySelector(`[value="Apply"], #applyRedeemableButton`).click()

try {
  setTimeout(() => {
    document.querySelector(`.swal2-confirm.button`).click()
  }, 2500)
} catch (__) {}

// Remove Code
document.querySelector(`.cart-total-label a`).click()

// Pre Apply
if(jQuery(`body:not(:has(#couponcode, [name="redeemableCode"])) [data-test="redeemable-label"]`).length) {
  document.querySelector(`[data-test="redeemable-label"]`).click()
}
```

# Shopify
```javascript 
// Iject item to cart 
shopifylink/products.json
jQuery.post('/cart/add.js', {
  quantity: 1,
  id: 32535120740449
});

// Submit Click 
const _ = `[name="checkout[reduction_code]"]:visible`;
const __ = `[name="checkout[reduction_code]"]`
const ___ = `button:contains("Apply"):visible`;
jQuery(_).each((x) => {
  document.querySelectorAll(__)[x].value = jQuery(_).val();
});
jQuery(___).removeAttr(`disabled`)
jQuery(___).removeClass(`btn--disabled`)
jQuery(___).click()
```