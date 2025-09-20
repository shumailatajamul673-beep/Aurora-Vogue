
document.addEventListener('DOMContentLoaded', function() {
  const orderForm = document.getElementById('orderForm');
  const selectedProductEl = document.getElementById('selectedProduct');
  const orderFormElement = document.getElementById('orderFormSubmit') || (orderForm ? orderForm.querySelector('form') : null);

  if (!orderForm || !selectedProductEl || !orderFormElement) {
    // Helpful console message if IDs don't match your HTML
    console.warn('Order form HTML elements not found. Make sure you have: #orderForm, #selectedProduct, and #orderFormSubmit (or a form inside #orderForm).');
    return;
  }

  // Open form with product info
  function openOrderForm(productName, productPrice) {
    selectedProductEl.textContent = `You are ordering: ${productName}${productPrice ? " - " + productPrice : ""}`;
    orderForm.style.display = 'flex';
    // focus first input for convenience
    const firstInput = orderForm.querySelector('input, textarea');
    if (firstInput) firstInput.focus();
  }

  // Close and reset form
  function closeOrderForm() {
    orderForm.style.display = 'none';
    selectedProductEl.textContent = '';
    try { orderFormElement.reset(); } catch(e) {}
  }

  // Expose to window so old inline onclick("openOrderForm(...)") still works
  window.openOrderForm = openOrderForm;

  // Attach listeners to buttons that have class "order-btn" and data-name/data-price
  document.querySelectorAll('.order-btn').forEach(btn => {
    btn.addEventListener('click', function() {
      const name = this.dataset.name || this.getAttribute('data-name') || this.getAttribute('data-product') || this.getAttribute('data-item') || this.textContent.trim();
      const price = this.dataset.price || this.getAttribute('data-price') || '';
      openOrderForm(name, price);
    });
  });

  // Also allow closing by clicking elements with .btn.cancel or clicking the overlay
  document.querySelectorAll('.btn.cancel, .order-close').forEach(el => {
    el.addEventListener('click', closeOrderForm);
  });
  // click outside (overlay) to close
  orderForm.addEventListener('click', function(e) {
    if (e.target === orderForm) closeOrderForm();
  });

  // Submit handler
  orderFormElement.addEventListener('submit', function(e) {
    e.preventDefault();
    const name = document.getElementById('customerName') ? document.getElementById('customerName').value.trim() : '';
    const address = document.getElementById('customerAddress') ? document.getElementById('customerAddress').value.trim() : '';
    const phone = document.getElementById('customerPhone') ? document.getElementById('customerPhone').value.trim() : '';
    const product = selectedProductEl.textContent;

    // TODO: send order to server / email / whatsapp here.
    alert(`📦 Order received!\n\n${product}\nName: ${name}\nAddress: ${address}\nPhone: ${phone}\n\nYou will be contacted shortly!`);

    closeOrderForm();
  });
});

