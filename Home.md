`
PRE CODE
if(!document.querySelector(`script[src = "https://ajax.googleapis.com/ajax/libs/jquery/2.2.0/jquery.min.js"]`).src) {
  const jquery = document.createElement('script');
  jquery.src = "https://code.jquery.com/jquery-3.6.0.slim.js";
  document.head.appendChild(jquery); 
}

var $j = jQuery.noConflict();

const VUEJS = document.createElement('script');
VUEJS.src = "https://unpkg.com/vue@next";
document.head.appendChild(VUEJS); 

const rmBtn = document.querySelector('.flex.mb1.items-center  span > svg'); const evt = new Event('click', { bubbles: true }); 
rmBtn.dispatchEvent(evt);

SUBMIT APPLY
document.querySelector('input[placeholder="Enter code"]').dispatchEvent(new Event('input', { bubbles: true }));
document.querySelector('input[placeholder="Enter code"]').dispatchEvent(new Event('keyup'));
document.querySelector('input[placeholder="Enter code"]').dispatchEvent(new Event('blur'));
document.querySelector('input[placeholder="Enter code"]').dispatchEvent(new Event('focus'));
$('button:contains("Apply")').click();

const _ = ``
document.querySelector(_).dispatchEvent(new Event('input', { bubbles: true }));
document.querySelector(_).dispatchEvent(new Event('keyup'));
document.querySelector(_).dispatchEvent(new Event('blur'));
document.querySelector(_).dispatchEvent(new Event('focus'));
document.querySelector(_).dispatchEvent(new Event('change'));
document.querySelector(``).click()

$('.app-entries-cart-containers-CouponInput-CouponInput_coupon_2YApI [type="text"]').change().blur().keyup().focus(); $('span:contains(Apply)').click();

$('form[name="checkout_payment"]').submit();

REMOVE [ Woocommerce]
document.querySelector(`.woocommerce-remove-coupon`).click()

document.querySelector(`.${$(`label:contains("Code") + input`).attr("class").split(" ").join(".")}`).dispatchEvent(new Event('input', { bubbles: true }));
document.querySelector(`.${$(`label:contains("Code") + input`).attr("class").split(" ").join(".")}`).dispatchEvent(new Event('keyup'));
document.querySelector(`.${$(`label:contains("Code") + input`).attr("class").split(" ").join(".")}`).dispatchEvent(new Event('blur'));
document.querySelector(`.${$(`label:contains("Code") + input`).attr("class").split(" ").join(".")}`).dispatchEvent(new Event('focus'));

document.querySelector(`.btn-promo-code`).click()

document.querySelector(``).dispatchEvent(new Event('input', {bubbles: true}));
document.querySelector(``).dispatchEvent(new Event('change'));
document.querySelector(``).click(); 

setTimeout(() => {
  $(``).click();
}, 500)

$(this).prev('input').val("hello world");

getEventListeners(document.querySelector('input[name="check_coupon_code"]'))

console.log("%c[LOGGER] %cLog Message", [ "color: #c549d4" ].join(";"), [ "color: #fff" ].join(";"));

$(`button`).on('click', () => {
    console.log("%c[Event] %cClick success", [ "color: #c549d4" ].join(";"), [ "color: #fff" ].join(";"));
   console.debug("%c[Event] %cClick success", [ "color: #c549d4" ].join(";"), [ "color: #fff" ].join(";"));
    throw("THROW SUBMIT CLICK")
});

DRUPAL

jQuery(`[value="Add"]`).mousedown()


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

AJAX

setTimeout(() => {
    $.ajax({
      type: 'DELETE',
      url: '/api/globalcart/current-cart/promocodes/',
      success: function(response) { 
        console.log(response.GlobalCartResponseModel.OnlineOrderSummary.CartTotal)
        var total = response.GlobalCartResponseModel.OnlineOrderSummary.CartTotal
        total = total.split('.')
        $('.orderTotal .osValue').html(`<span class="currencySymbol">$</span>${total[0]}.<span class="currencyCents">${total[1]}</span>
        `);
     },
    });
    
}, 4000)

const debug = true;

function log(message) {
  if (debug) { 
    console.log(message);
  }
}

log(("%c[Trigger] %cClick success", [ "color: #c549d4" ].join(";"), [ "color: #fff" ].join(";")); // prints if debug is true

// angular remove modal
$('html').removeClass(`ngdialog-open`);
$('body').removeClass(`ngdialog-open`);
$('.ngdialog').remove()

#mz-carttable-total:not(:contains('$0.00')),

PARA SA MAG NEXT PAGE 
var url = window.location.href;
var cartURL = /rvautoparts\.com\/view_cart\.asp/g.test(url)
var params;
if (cartURL) {
    const form_data = new FormData()
  form_data.append('remove', 0)
    $(".cart-item").each((index) => {
        form_data.append(`qty${index}`, $(`[name="qty${index}"]`).val())
        form_data.append(`colid${index}`, $(`[name="colid${index}"]`).val())
    });
    
    form_data.append(`coupon_code`, $("#coupon_code").val())
    form_data.append(`shipping_country`, $("#shipping_country").val())
    form_data.append(`shipping_state`, $("#shipping_state").val() || '')
    form_data.append(`shipping_zip`, $("#shipping_zip").val() || '')
    
    fetch(`${window.location.origin}/recalculate.asp`, {
        "referrerPolicy": "strict-origin-when-cross-origin",
        "body": form_data,
        "method": "POST",
    }).then(res => window.location.reload())
        .catch(err => { })
} else {
  $(`button:contains("Apply")`).click();
}

-------------------------- new Version
https://www.barnes4wd.com/ 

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

document.querySelector(`.remove-promo`).click()

SHOPIFY BYPASS ADD ITEM
shopifylink/products.json
jQuery.post('/cart/add.js', {
  quantity: 1,
  id: 32535120740449
});

document.designMode = 'on'

ALERT CONFIRM
alert = (data) => { 
  console.log(`%c[COUPON MESSAGE] %c${data}`, [ "color: #c549d4" ].join(";"), [ "color: #000" ].join(";"));
};

var e = $.Event(“keydown”, { keyCode: 13});
$(“body”).trigger(e);

Conditional statement

body:has(#promobox):not(:has(#applied-promotion))
condition above is similar to (if converted to if statement):
if (condition 1 && condition 2) {
	// do something
}

DECIMAL FOR FINAL PRICE RegEX

parseFloat(/(\d,\d|\d)+(.\d{1,5})?/g.exec(document.querySelector(`#main .cart-summary-line.cart-total`).textContent)[0].replace(",", "")) / 100

COUPON CODE FINDER RegEx

(\w+(\d+)|\w+ (\d+))

KATONG NAAY MODAL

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

remove code
document.querySelector(`.cart-total-label a`).click()

pre apply
if(jQuery(`body:not(:has(#couponcode, [name="redeemableCode"])) [data-test="redeemable-label"]`).length) {
  document.querySelector(`[data-test="redeemable-label"]`).click()
}

SQUARESPACE framework
document.querySelector(`#checkout [data-test='remove-discount-button']`).click()

MUTATION OBSERVER
qvcuk.com

// identify an element to observe
const elementToObserve = document.querySelector("#targetElementId");

// create a new instance of `MutationObserver` named `observer`,
// passing it a callback function
const observer = new MutationObserver(function() {
    console.log('callback that runs when observer is triggered');
});

// call `observe()` on that MutationObserver instance,
// passing it the element to observe, and the options object
observer.observe(elementToObserve, {subtree: true, childList: true});

SHOPIFY CUSTOM
const _ = `[name="checkout[reduction_code]"]:visible`;
const __ = `[name="checkout[reduction_code]"]`
const ___ = `button:contains("Apply"):visible`;
jQuery(_).each((x) => {
  document.querySelectorAll(__)[x].value = jQuery(_).val();
});
jQuery(___).removeAttr(`disabled`)
jQuery(___).removeClass(`btn--disabled`)
jQuery(___).click()
`