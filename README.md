# HOUSE-RENT
🏡 A simple and responsive website for house rentals — allowing users to browse available homes for rent with prices, locations, and photos.
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HomeHaven Horizon | Find Your Perfect Rental</title>
    <link rel="stylesheet" href="style.css">
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
      tailwind.config = {
        darkMode: 'class',
        theme: {
          extend: {
            colors: {
              primary: {
                500: '#6366f1',
              },
              secondary: {
                500: '#a855f7',
              }
            }
          }
        }
      }
    </script>
    <script src="https://cdn.jsdelivr.net/npm/feather-icons/dist/feather.min.js"></script>
    <script src="https://unpkg.com/feather-icons"></script>
    <script src="https://cdn.jsdelivr.net/npm/vanta@latest/dist/vanta.net.min.js"></script>
</head>
<body class="bg-gray-900 text-gray-100 min-h-screen flex flex-col">
    <custom-navbar></custom-navbar>
    
    <main class="flex-grow">
      <!-- Hero Section -->
      <section class="relative overflow-hidden">
        <div id="vanta-bg" class="absolute inset-0 z-0"></div>
        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-24 md:py-32 text-center">
          <h1 class="text-4xl md:text-5xl lg:text-6xl font-bold mb-6">Find Your Perfect <span class="text-primary-500">Home</span></h1>
          <p class="text-xl md:text-2xl max-w-3xl mx-auto mb-8">Discover thousands of rental properties across the country with our secure, easy-to-use platform.</p>
          
          <div class="bg-gray-800 bg-opacity-70 backdrop-blur-md rounded-xl p-6 max-w-4xl mx-auto">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
              <div class="md:col-span-2">
                <label for="location" class="block text-sm font-medium mb-1 text-left">Location</label>
                <div class="relative">
                  <input type="text" id="location" placeholder="City, neighborhood..." class="w-full px-4 py-3 rounded-lg bg-gray-700 border-gray-600 focus:ring-primary-500 focus:border-primary-500">
                  <i data-feather="map-pin" class="absolute right-3 top-3.5 text-gray-400"></i>
                </div>
              </div>
              <div>
                <label for="property-type" class="block text-sm font-medium mb-1 text-left">Type</label>
                <select id="property-type" class="w-full px-4 py-3 rounded-lg bg-gray-700 border-gray-600 focus:ring-primary-500 focus:border-primary-500">
                  <option>Any</option>
                  <option>Apartment</option>
                  <option>House</option>
                  <option>Condo</option>
                  <option>Studio</option>
                </select>
              </div>
              <div>
                <button class="w-full h-full bg-primary-500 hover:bg-primary-600 text-white font-medium rounded-lg px-4 py-3 transition-colors duration-200 flex items-center justify-center">
                  <i data-feather="search" class="mr-2"></i> Search
                </button>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Featured Properties -->
      <section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
        <div class="flex justify-between items-center mb-10">
          <h2 class="text-2xl md:text-3xl font-bold">Featured <span class="text-primary-500">Properties</span></h2>
          <a href="#" class="text-primary-500 hover:underline flex items-center">
            View all <i data-feather="chevron-right" class="ml-1"></i>
          </a>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          <!-- Property Card 1 -->
          <div class="bg-gray-800 rounded-xl overflow-hidden hover:shadow-lg transition-shadow duration-300">
            <div class="relative">
              <img src="http://static.photos/real-estate/640x360/1" alt="Modern Apartment" class="w-full h-60 object-cover">
              <div class="absolute top-3 right-3 bg-gray-900 bg-opacity-70 text-primary-500 font-bold px-3 py-1 rounded-lg">
                $1,200/mo
              </div>
            </div>
            <div class="p-6">
              <h3 class="text-xl font-bold mb-2">Modern Downtown Apartment</h3>
              <div class="flex items-center text-gray-400 mb-4">
                <i data-feather="map-pin" class="w-4 h-4 mr-1"></i>
                <span class="text-sm">New York, NY</span>
              </div>
              <div class="flex items-center justify-between mb-4">
                <div class="flex space-x-4 text-sm">
                  <span class="flex items-center"><i data-feather="home" class="w-4 h-4 mr-1"></i> Apartment</span>
                  <span class="flex items-center"><i data-feather="square" class="w-4 h-4 mr-1"></i> 850 sqft</span>
                </div>
                <div class="flex items-center">
                  <i data-feather="star" class="w-4 h-4 text-yellow-400 mr-1"></i>
                  <span>4.8</span>
                </div>
              </div>
              <a href="#" class="block w-full bg-primary-500 hover:bg-primary-600 text-white text-center font-medium py-2 px-4 rounded-lg transition-colors duration-200">View Details</a>
            </div>
          </div>

          <!-- Property Card 2 -->
          <div class="bg-gray-800 rounded-xl overflow-hidden hover:shadow-lg transition-shadow duration-300">
            <div class="relative">
              <img src="http://static.photos/real-estate/640x360/2" alt="Cozy House" class="w-full h-60 object-cover">
              <div class="absolute top-3 right-3 bg-gray-900 bg-opacity-70 text-primary-500 font-bold px-3 py-1 rounded-lg">
                $2,300/mo
              </div>
            </div>
            <div class="p-6">
              <h3 class="text-xl font-bold mb-2">Cozy Suburban House</h3>
              <div class="flex items-center text-gray-400 mb-4">
                <i data-feather="map-pin" class="w-4 h-4 mr-1"></i>
                <span class="text-sm">Austin, TX</span>
              </div>
              <div class="flex items-center justify-between mb-4">
                <div class="flex space-x-4 text-sm">
                  <span class="flex items-center"><i data-feather="home" class="w-4 h-4 mr-1"></i> House</span>
                  <span class="flex items-center"><i data-feather="square" class="w-4 h-4 mr-1"></i> 1,200 sqft</span>
                </div>
                <div class="flex items-center">
                  <i data-feather="star" class="w-4 h-4 text-yellow-400 mr-1"></i>
                  <span>4.9</span>
                </div>
              </div>
              <a href="#" class="block w-full bg-primary-500 hover:bg-primary-600 text-white text-center font-medium py-2 px-4 rounded-lg transition-colors duration-200">View Details</a>
            </div>
          </div>

          <!-- Property Card 3 -->
          <div class="bg-gray-800 rounded-xl overflow-hidden hover:shadow-lg transition-shadow duration-300">
            <div class="relative">
              <img src="http://static.photos/real-estate/640x360/3" alt="Luxury Condo" class="w-full h-60 object-cover">
              <div class="absolute top-3 right-3 bg-gray-900 bg-opacity-70 text-primary-500 font-bold px-3 py-1 rounded-lg">
                $3,500/mo
              </div>
            </div>
            <div class="p-6">
              <h3 class="text-xl font-bold mb-2">Luxury Waterfront Condo</h3>
              <div class="flex items-center text-gray-400 mb-4">
                <i data-feather="map-pin" class="w-4 h-4 mr-1"></i>
                <span class="text-sm">Miami, FL</span>
              </div>
              <div class="flex items-center justify-between mb-4">
                <div class="flex space-x-4 text-sm">
                  <span class="flex items-center"><i data-feather="home" class="w-4 h-4 mr-1"></i> Condo</span>
                  <span class="flex items-center"><i data-feather="square" class="w-4 h-4 mr-1"></i> 1,500 sqft</span>
                </div>
                <div class="flex items-center">
                  <i data-feather="star" class="w-4 h-4 text-yellow-400 mr-1"></i>
                  <span>4.7</span>
                </div>
              </div>
              <a href="#" class="block w-full bg-primary-500 hover:bg-primary-600 text-white text-center font-medium py-2 px-4 rounded-lg transition-colors duration-200">View Details</a>
            </div>
          </div>
        </div>
      </section>

      <!-- How It Works -->
      <section class="bg-gray-800 py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-2xl md:text-3xl font-bold text-center mb-12">How <span class="text-primary-500">HomeHaven</span> Works</h2>
          
          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="text-center">
              <div class="bg-primary-500 bg-opacity-20 w-16 h-16 rounded-xl flex items-center justify-center mx-auto mb-4">
                <i data-feather="search" class="w-8 h-8 text-primary-500"></i>
              </div>
              <h3 class="text-xl font-bold mb-2">Find Your Property</h3>
              <p class="text-gray-400">Browse thousands of verified listings with high-quality photos and detailed information.</p>
            </div>
            
            <div class="text-center">
              <div class="bg-primary-500 bg-opacity-20 w-16 h-16 rounded-xl flex items-center justify-center mx-auto mb-4">
                <i data-feather="message-square" class="w-8 h-8 text-primary-500"></i>
              </div>
              <h3 class="text-xl font-bold mb-2">Contact the Owner</h3>
              <p class="text-gray-400">Use our secure messaging system to ask questions and schedule viewings.</p>
            </div>
            
            <div class="text-center">
              <div class="bg-primary-500 bg-opacity-20 w-16 h-16 rounded-xl flex items-center justify-center mx-auto mb-4">
                <i data-feather="check-circle" class="w-8 h-8 text-primary-500"></i>
              </div>
              <h3 class="text-xl font-bold mb-2">Book & Move In</h3>
              <p class="text-gray-400">Complete the rental process online and move into your new home stress-free.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Testimonials -->
      <section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
        <h2 class="text-2xl md:text-3xl font-bold text-center mb-12">What Our <span class="text-primary-500">Tenants</span> Say</h2>
        
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          <div class="bg-gray-800 p-6 rounded-xl">
            <div class="flex items-center mb-4">
              <img src="http://static.photos/people/200x200/1" alt="Sarah J." class="w-12 h-12 rounded-full mr-4">
              <div>
                <h4 class="font-bold">Sarah J.</h4>
                <div class="flex">
                  <i data-feather="star" class="w-4 h-4 text-yellow-400 fill-current"></i>
                  <i data-feather="star" class="w-4 h-4 text-yellow-400 fill-current"></i>
                  <i data-feather="star" class="w-4 h-4 text-yellow-400 fill-current"></i>
                  <i data-feather="star" class="w-4 h-4 text-yellow-400 fill-current"></i>
                  <i data-feather="star" class="w-4 h-4 text-yellow-400 fill-current"></i>
                </div>
              </div>
            </div>
            <p class="text-gray-300">"Found my dream apartment within days! The platform made it so easy to connect with the landlord and complete all paperwork online."</p>
          </div>
          
          <div class="bg-gray-800 p-6 rounded-xl">
            <div class="flex items-center mb-4">
              <img src="http://static.photos/people/200x200/2" alt="Michael T." class="w-12 h-12 rounded-full mr-4">
              <div>
                <h4 class="font-bold">Michael T.</h4>
                <div class="flex">
                  <i data-feather="star" class="w-4 h-4 text-yellow-400 fill-current"></i>
                  <i data-feather="star" class="w-4 h-4 text-yellow-400 fill-current"></i>
                  <i data-feather="star" class="w-4 h-4 text-yellow-400 fill-current"></i>
                  <i data-feather="star" class="w-4 h-4 text-yellow-400 fill-current"></i>
                  <i data-feather="star" class="w-4 h-4 text-yellow-400"></i>
                </div>
              </div>
            </div>
            <p class="text-gray-300">"As a property owner, I've had great success finding reliable tenants through HomeHaven. The verification system gives me peace of mind."</p>
          </div>
          
          <div class="bg-gray-800 p-6 rounded-xl">
            <div class="flex items-center mb-4">
              <img src="http://static.photos/people/200x200/3" alt="Lisa M." class="w-12 h-12 rounded-full mr-4">
              <div>
                <h4 class="font-bold">Lisa M.</h4>
                <div class="flex">
                  <i data-feather="star" class="w-4 h-4 text-yellow-400 fill-current"></i>
                  <i data-feather="star" class="w-4 h-4 text-yellow-400 fill-current"></i>
                  <i data-feather="star" class="w-4 h-4 text-yellow-400 fill-current"></i>
                  <i data-feather="star" class="w-4 h-4 text-yellow-400 fill-current"></i>
                  <i data-feather="star" class="w-4 h-4 text-yellow-400 fill-current"></i>
                </div>
              </div>
            </div>
            <p class="text-gray-300">"The video tours saved me so much time! I could narrow down my options before scheduling in-person viewings. Highly recommended!"</p>
          </div>
        </div>
      </section>
    </main>

    <custom-footer></custom-footer>

    <script src="components/navbar.js"></script>
    <script src="components/footer.js"></script>
    <script src="script.js"></script>
    <script>
      feather.replace();
      VANTA.NET({
        el: "#vanta-bg",
        mouseControls: true,
        touchControls: true,
        gyroControls: false,
        minHeight: 200.00,
        minWidth: 200.00,
        scale: 1.00,
        scaleMobile: 1.00,
        color: 0x6366f1,
        backgroundColor: 0x111827,
        points: 12.00,
        maxDistance: 25.00,
        spacing: 17.00
      });
    </script>
</body>
</html>
