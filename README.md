<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Macdon Carwash</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    function sendToWhatsApp() {
      let name = document.getElementById('name').value;
      let phone = document.getElementById('phone').value;
      let service = document.getElementById('service').value;
      let address = document.getElementById('address').value;let message = `Hello, I want to book a service:%0AName: ${name}%0APhone: ${phone}%0AService: ${service}%0AAddress: ${address}`;

  window.open(`https://wa.me/2348132908942?text=${message}`, '_blank');
}

  </script>
</head>
<body class="bg-gray-100 text-gray-800">  <!-- Header -->  <header class="bg-blue-600 text-white p-6 shadow-md">
    <div class="max-w-6xl mx-auto flex justify-between items-center">
      <h1 class="text-2xl font-bold">Macdon Carwash</h1>
      <a href="https://wa.me/2348132908942" class="bg-white text-blue-600 px-4 py-2 rounded-xl font-semibold">Book on WhatsApp</a>
    </div>
  </header>  <!-- Hero -->  <section class="text-center py-16 bg-white">
    <h2 class="text-4xl font-bold mb-4">Premium Car Wash in Abuja</h2>
    <p class="text-lg mb-6">Pickup • Engine Wash • Rug Cleaning • Full Detailing</p>
    <a href="https://wa.me/2348132908942" class="bg-blue-600 text-white px-6 py-3 rounded-2xl">Book Now</a>
  </section>  <!-- Services -->  <section class="py-12 max-w-6xl mx-auto">
    <h3 class="text-3xl font-bold text-center mb-10">Our Services</h3>
    <div class="grid md:grid-cols-4 gap-6">
      <div class="bg-white p-6 rounded-2xl shadow">Car Pickup & Wash</div>
      <div class="bg-white p-6 rounded-2xl shadow">Rug Washing</div>
      <div class="bg-white p-6 rounded-2xl shadow">Engine Wash</div>
      <div class="bg-white p-6 rounded-2xl shadow">Thorough Wash</div>
    </div>
  </section>  <!-- Booking Form -->  <section class="bg-blue-50 py-12">
    <div class="max-w-3xl mx-auto">
      <h3 class="text-3xl font-bold text-center mb-6">Book via WhatsApp</h3>
      <div class="grid gap-4">
        <input id="name" type="text" placeholder="Your Name" class="p-3 rounded-xl">
        <input id="phone" type="tel" placeholder="Phone Number" class="p-3 rounded-xl">
        <select id="service" class="p-3 rounded-xl">
          <option>Car Wash</option>
          <option>Engine Wash</option>
          <option>Rug Cleaning</option>
          <option>Full Detailing</option>
        </select>
        <textarea id="address" placeholder="Pickup Address" class="p-3 rounded-xl"></textarea>
        <button onclick="sendToWhatsApp()" class="bg-green-600 text-white p-3 rounded-xl">Send Booking</button>
      </div>
    </div>
  </section>  <!-- Map -->  <section class="py-12">
    <h3 class="text-3xl font-bold text-center mb-6">Find Us</h3>
    <div class="max-w-4xl mx-auto">
      <iframe class="w-full h-80 rounded-2xl" src="https://maps.google.com/maps?q=Abuja&t=&z=13&ie=UTF8&iwloc=&output=embed"></iframe>
    </div>
  </section>  <!-- Testimonials -->  <section class="bg-white py-12">
    <h3 class="text-3xl font-bold text-center mb-10">What Customers Say</h3>
    <div class="max-w-5xl mx-auto grid md:grid-cols-3 gap-6">
      <div class="p-4 shadow rounded-2xl">"Very clean job! My car looks new again."</div>
      <div class="p-4 shadow rounded-2xl">"Fast pickup and delivery. Highly recommend."</div>
      <div class="p-4 shadow rounded-2xl">"Best carwash service in Abuja!"</div>
    </div>
  </section>  <!-- Contact -->  <section class="py-12 text-center">
    <h3 class="text-3xl font-bold mb-4">Contact</h3>
    <a href="https://wa.me/2348132908942" class="bg-green-500 text-white px-6 py-3 rounded-2xl">Chat on WhatsApp</a>
    <p class="mt-4">08132908942</p>
  </section>  <footer class="bg-gray-800 text-white text-center p-4">
    <p>© 2026 Macdon Carwash</p>
  </footer></body>
</html>
