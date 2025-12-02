# TOKO-BERAS-RENDY
#renz toke
<html lang="id">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Toko Beras</title>
  <script src="/_sdk/element_sdk.js"></script>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    body {
      box-sizing: border-box;
    }
    
    * {
      box-sizing: border-box;
    }

    .product-card {
      transition: transform 0.3s ease, box-shadow 0.3s ease;
    }

    .product-card:hover {
      transform: translateY(-5px);
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
    }

    .icon-wrapper {
      width: 80px;
      height: 80px;
      margin: 0 auto 1rem;
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 50%;
    }
  </style>
  <style>@view-transition { navigation: auto; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
 </head>
 <body class="min-h-full">
  <div id="app" class="w-full min-h-full"></div>
  <script>
    const defaultConfig = {
      store_name: "Toko Beras Berkah",
      tagline: "Beras Berkualitas, Harga Terjangkau",
      product1_name: "Beras 1 Liter",
      product1_price: "Rp 23.000",
      product2_name: "Karung Kecil (20kg)",
      product2_price: "Rp 240.000",
      product3_name: "Karung Besar (50kg)",
      product3_price: "Rp 500.000",
      phone_number: "085830692103",
      bank_name: "Bank Mandiri",
      account_number: "1234567890",
      account_holder: "Nama Pemilik",
      dana_number: "085830692103",
      footer_text: "© 2024 Toko Beras. Melayani dengan sepenuh hati.",
      background_color: "#f8f9fa",
      surface_color: "#ffffff",
      text_color: "#2d3748",
      primary_action_color: "#10b981",
      secondary_action_color: "#f59e0b",
      font_family: "system-ui",
      font_size: 16
    };

    async function onConfigChange(config) {
      const customFont = config.font_family || defaultConfig.font_family;
      const baseFontStack = '-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif';
      const fontFamily = `${customFont}, ${baseFontStack}`;
      const baseSize = config.font_size || defaultConfig.font_size;
      
      const bgColor = config.background_color || defaultConfig.background_color;
      const surfaceColor = config.surface_color || defaultConfig.surface_color;
      const textColor = config.text_color || defaultConfig.text_color;
      const primaryColor = config.primary_action_color || defaultConfig.primary_action_color;
      const secondaryColor = config.secondary_action_color || defaultConfig.secondary_action_color;

      const app = document.getElementById('app');
      app.style.backgroundColor = bgColor;
      app.style.fontFamily = fontFamily;
      app.style.color = textColor;

      app.innerHTML = `
        <!-- Header -->
        <header style="background-color: ${surfaceColor}; box-shadow: 0 2px 8px rgba(0,0,0,0.1);" class="w-full py-6">
          <div class="max-w-6xl mx-auto px-6">
            <div class="text-center">
              <div style="width: 80px; height: 80px; background-color: ${primaryColor}; margin: 0 auto 1rem; display: flex; align-items: center; justify-content: center; border-radius: 50%;">
                <svg style="width: 48px; height: 48px; fill: white;" viewBox="0 0 24 24">
                  <path d="M12,2L1,7V9H23V7L12,2M3,11V19H6V11H3M8,11V19H11V11H8M13,11V19H16V11H13M18,11V19H21V11H18M1,21V23H23V21H1Z"/>
                </svg>
              </div>
              <h1 id="store-name" style="font-size: ${baseSize * 2.5}px; font-weight: bold; margin-bottom: 0.5rem; font-family: ${fontFamily};">
                ${config.store_name || defaultConfig.store_name}
              </h1>
              <p id="tagline" style="font-size: ${baseSize * 1.25}px; color: ${secondaryColor}; font-family: ${fontFamily};">
                ${config.tagline || defaultConfig.tagline}
              </p>
            </div>
          </div>
        </header>

        <!-- Hero Image Section -->
        <section class="w-full py-8" style="background-color: ${surfaceColor};">
          <div class="max-w-4xl mx-auto px-6">
            <div style="border-radius: 16px; overflow: hidden; box-shadow: 0 8px 24px rgba(0,0,0,0.12);">
              <svg viewBox="0 0 800 400" style="width: 100%; height: auto; display: block;">
                <!-- Background -->
                <rect width="800" height="400" fill="#fef3c7"/>
                
                <!-- Rice grains scattered -->
                <ellipse cx="150" cy="180" rx="8" ry="12" fill="#f5f5dc" opacity="0.9"/>
                <ellipse cx="170" cy="190" rx="9" ry="13" fill="#fff8dc" opacity="0.95"/>
                <ellipse cx="155" cy="205" rx="7" ry="11" fill="#faf8f0" opacity="0.9"/>
                <ellipse cx="180" cy="210" rx="8" ry="12" fill="#f5f5dc" opacity="0.85"/>
                <ellipse cx="165" cy="225" rx="9" ry="13" fill="#fff8dc" opacity="0.9"/>
                
                <ellipse cx="250" cy="160" rx="8" ry="12" fill="#fff8dc" opacity="0.9"/>
                <ellipse cx="270" cy="175" rx="7" ry="11" fill="#f5f5dc" opacity="0.95"/>
                <ellipse cx="260" cy="190" rx="9" ry="13" fill="#faf8f0" opacity="0.9"/>
                <ellipse cx="285" cy="195" rx="8" ry="12" fill="#fff8dc" opacity="0.85"/>
                
                <ellipse cx="350" cy="170" rx="9" ry="13" fill="#f5f5dc" opacity="0.9"/>
                <ellipse cx="370" cy="185" rx="8" ry="12" fill="#fff8dc" opacity="0.95"/>
                <ellipse cx="360" cy="200" rx="7" ry="11" fill="#faf8f0" opacity="0.9"/>
                
                <ellipse cx="550" cy="180" rx="8" ry="12" fill="#fff8dc" opacity="0.9"/>
                <ellipse cx="570" cy="195" rx="9" ry="13" fill="#f5f5dc" opacity="0.95"/>
                <ellipse cx="560" cy="210" rx="7" ry="11" fill="#faf8f0" opacity="0.9"/>
                <ellipse cx="585" cy="215" rx="8" ry="12" fill="#fff8dc" opacity="0.85"/>
                
                <ellipse cx="650" cy="165" rx="9" ry="13" fill="#f5f5dc" opacity="0.9"/>
                <ellipse cx="670" cy="180" rx="8" ry="12" fill="#fff8dc" opacity="0.95"/>
                <ellipse cx="660" cy="195" rx="7" ry="11" fill="#faf8f0" opacity="0.9"/>
                
                <!-- Rice bowl -->
                <ellipse cx="400" cy="250" rx="120" ry="30" fill="#e0e7ff"/>
                <path d="M 280 250 Q 280 320 400 340 Q 520 320 520 250" fill="#eef2ff" stroke="#c7d2fe" stroke-width="3"/>
                
                <!-- Rice pile in bowl -->
                <ellipse cx="400" cy="235" rx="100" ry="35" fill="#fff8dc"/>
                <ellipse cx="400" cy="220" rx="85" ry="30" fill="#faf8f0"/>
                <ellipse cx="400" cy="210" rx="70" ry="25" fill="#ffffff"/>
                
                <!-- Individual rice grains on top -->
                <ellipse cx="380" cy="200" rx="6" ry="9" fill="#f5f5dc"/>
                <ellipse cx="395" cy="198" rx="7" ry="10" fill="#fff8dc"/>
                <ellipse cx="410" cy="201" rx="6" ry="9" fill="#faf8f0"/>
                <ellipse cx="425" cy="203" rx="7" ry="10" fill="#f5f5dc"/>
                
                <!-- Quality badge -->
                <circle cx="650" cy="100" r="60" fill="${primaryColor}" opacity="0.95"/>
                <text x="650" y="95" text-anchor="middle" fill="white" font-size="24" font-weight="bold">100%</text>
                <text x="650" y="115" text-anchor="middle" fill="white" font-size="16">QUALITY</text>
              </svg>
            </div>
            <p style="text-align: center; margin-top: 1.5rem; font-size: ${baseSize * 1.125}px; font-weight: 600; color: ${primaryColor}; font-family: ${fontFamily};">
              🌾 Beras Berkualitas Super - Pulen, Wangi & Bergizi 🌾
            </p>
          </div>
        </section>

        <!-- Products Section -->
        <section class="w-full py-12">
          <div class="max-w-6xl mx-auto px-6">
            <h2 style="font-size: ${baseSize * 2}px; font-weight: bold; text-align: center; margin-bottom: 3rem; font-family: ${fontFamily};">
              Daftar Harga
            </h2>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
              <!-- Product 1 -->
              <div class="product-card" style="background-color: ${surfaceColor}; padding: 2rem; border-radius: 12px; box-shadow: 0 4px 12px rgba(0,0,0,0.08);">
                <div style="width: 80px; height: 80px; background-color: ${secondaryColor}; margin: 0 auto 1rem; display: flex; align-items: center; justify-content: center; border-radius: 50%;">
                  <svg style="width: 48px; height: 48px; fill: white;" viewBox="0 0 24 24">
                    <path d="M20,8H4V6H20M20,18H4V12H20M20,4H4C2.89,4 2,4.89 2,6V18A2,2 0 0,0 4,20H20A2,2 0 0,0 22,18V6C22,4.89 21.1,4 20,4Z"/>
                  </svg>
                </div>
                <h3 id="product1-name" style="font-size: ${baseSize * 1.5}px; font-weight: 600; text-align: center; margin-bottom: 1rem; font-family: ${fontFamily};">
                  ${config.product1_name || defaultConfig.product1_name}
                </h3>
                <p id="product1-price" style="font-size: ${baseSize * 1.75}px; font-weight: bold; text-align: center; color: ${primaryColor}; font-family: ${fontFamily};">
                  ${config.product1_price || defaultConfig.product1_price}
                </p>
              </div>

              <!-- Product 2 -->
              <div class="product-card" style="background-color: ${surfaceColor}; padding: 2rem; border-radius: 12px; box-shadow: 0 4px 12px rgba(0,0,0,0.08);">
                <div style="width: 80px; height: 80px; background-color: ${secondaryColor}; margin: 0 auto 1rem; display: flex; align-items: center; justify-content: center; border-radius: 50%;">
                  <svg style="width: 48px; height: 48px; fill: white;" viewBox="0 0 24 24">
                    <path d="M21,16.5C21,16.88 20.79,17.21 20.47,17.38L12.57,21.82C12.41,21.94 12.21,22 12,22C11.79,22 11.59,21.94 11.43,21.82L3.53,17.38C3.21,17.21 3,16.88 3,16.5V7.5C3,7.12 3.21,6.79 3.53,6.62L11.43,2.18C11.59,2.06 11.79,2 12,2C12.21,2 12.41,2.06 12.57,2.18L20.47,6.62C20.79,6.79 21,7.12 21,7.5V16.5M12,4.15L6.04,7.5L12,10.85L17.96,7.5L12,4.15M5,15.91L11,19.29V12.58L5,9.21V15.91M19,15.91V9.21L13,12.58V19.29L19,15.91Z"/>
                  </svg>
                </div>
                <h3 id="product2-name" style="font-size: ${baseSize * 1.5}px; font-weight: 600; text-align: center; margin-bottom: 1rem; font-family: ${fontFamily};">
                  ${config.product2_name || defaultConfig.product2_name}
                </h3>
                <p id="product2-price" style="font-size: ${baseSize * 1.75}px; font-weight: bold; text-align: center; color: ${primaryColor}; font-family: ${fontFamily};">
                  ${config.product2_price || defaultConfig.product2_price}
                </p>
              </div>

              <!-- Product 3 -->
              <div class="product-card" style="background-color: ${surfaceColor}; padding: 2rem; border-radius: 12px; box-shadow: 0 4px 12px rgba(0,0,0,0.08);">
                <div style="width: 80px; height: 80px; background-color: ${secondaryColor}; margin: 0 auto 1rem; display: flex; align-items: center; justify-content: center; border-radius: 50%;">
                  <svg style="width: 48px; height: 48px; fill: white;" viewBox="0 0 24 24">
                    <path d="M12,2L1,7V9H23V7L12,2M1,10V21H5V10H1M6,10V21H10V10H6M11,10V21H13V10H11M14,10V21H18V10H14M19,10V21H23V10H19Z"/>
                  </svg>
                </div>
                <h3 id="product3-name" style="font-size: ${baseSize * 1.5}px; font-weight: 600; text-align: center; margin-bottom: 1rem; font-family: ${fontFamily};">
                  ${config.product3_name || defaultConfig.product3_name}
                </h3>
                <p id="product3-price" style="font-size: ${baseSize * 1.75}px; font-weight: bold; text-align: center; color: ${primaryColor}; font-family: ${fontFamily};">
                  ${config.product3_price || defaultConfig.product3_price}
                </p>
              </div>
            </div>
          </div>
        </section>

        <!-- Contact & Payment Section -->
        <section class="w-full py-12" style="background-color: ${surfaceColor};">
          <div class="max-w-4xl mx-auto px-6">
            <h2 style="font-size: ${baseSize * 2}px; font-weight: bold; text-align: center; margin-bottom: 3rem; font-family: ${fontFamily};">
              Hubungi Kami
            </h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
              <!-- Contact Info -->
              <div style="background-color: ${bgColor}; padding: 2rem; border-radius: 12px;">
                <div class="flex items-start mb-4">
                  <div style="width: 48px; height: 48px; background-color: ${primaryColor}; border-radius: 50%; display: flex; align-items: center; justify-content: center; flex-shrink: 0;">
                    <svg style="width: 24px; height: 24px; fill: white;" viewBox="0 0 24 24">
                      <path d="M6.62,10.79C8.06,13.62 10.38,15.94 13.21,17.38L15.41,15.18C15.69,14.9 16.08,14.82 16.43,14.93C17.55,15.3 18.75,15.5 20,15.5A1,1 0 0,1 21,16.5V20A1,1 0 0,1 20,21A17,17 0 0,1 3,4A1,1 0 0,1 4,3H7.5A1,1 0 0,1 8.5,4C8.5,5.25 8.7,6.45 9.07,7.57C9.18,7.92 9.1,8.31 8.82,8.59L6.62,10.79Z"/>
                    </svg>
                  </div>
                  <div class="ml-4">
                    <h3 style="font-size: ${baseSize * 1.25}px; font-weight: 600; margin-bottom: 0.5rem; font-family: ${fontFamily};">
                      Telepon/WhatsApp
                    </h3>
                    <p id="phone-number" style="font-size: ${baseSize}px; font-family: ${fontFamily};">
                      ${config.phone_number || defaultConfig.phone_number}
                    </p>
                  </div>
                </div>
              </div>

              <!-- Payment Info -->
              <div style="background-color: ${bgColor}; padding: 2rem; border-radius: 12px;">
                <div class="flex items-start mb-4">
                  <div style="width: 48px; height: 48px; background-color: ${secondaryColor}; border-radius: 50%; display: flex; align-items: center; justify-content: center; flex-shrink: 0;">
                    <svg style="width: 24px; height: 24px; fill: white;" viewBox="0 0 24 24">
                      <path d="M20,8H4V6H20M20,18H4V12H20M20,4H4C2.89,4 2,4.89 2,6V18A2,2 0 0,0 4,20H20A2,2 0 0,0 22,18V6C22,4.89 21.1,4 20,4Z"/>
                    </svg>
                  </div>
                  <div class="ml-4">
                    <h3 style="font-size: ${baseSize * 1.25}px; font-weight: 600; margin-bottom: 0.5rem; font-family: ${fontFamily};">
                      Rekening Bank
                    </h3>
                    <p id="bank-name" style="font-size: ${baseSize}px; font-weight: 600; margin-bottom: 0.25rem; font-family: ${fontFamily};">
                      ${config.bank_name || defaultConfig.bank_name}
                    </p>
                    <p id="account-number" style="font-size: ${baseSize * 1.125}px; font-weight: bold; margin-bottom: 0.25rem; font-family: ${fontFamily};">
                      ${config.account_number || defaultConfig.account_number}
                    </p>
                    <p id="account-holder" style="font-size: ${baseSize * 0.875}px; font-family: ${fontFamily};">
                      a.n. ${config.account_holder || defaultConfig.account_holder}
                    </p>
                  </div>
                </div>
                
                <!-- DANA Payment -->
                <div class="flex items-start">
                  <div style="width: 48px; height: 48px; background-color: #108ee9; border-radius: 50%; display: flex; align-items: center; justify-content: center; flex-shrink: 0;">
                    <svg style="width: 24px; height: 24px; fill: white;" viewBox="0 0 24 24">
                      <path d="M20,18H4V8H20M20,6H4C2.89,6 2,6.89 2,8V18A2,2 0 0,0 4,20H20A2,2 0 0,0 22,18V8C22,6.89 21.1,6 20,6M12,12A2,2 0 0,1 14,14A2,2 0 0,1 12,16A2,2 0 0,1 10,14A2,2 0 0,1 12,12Z"/>
                    </svg>
                  </div>
                  <div class="ml-4">
                    <h3 style="font-size: ${baseSize * 1.25}px; font-weight: 600; margin-bottom: 0.5rem; font-family: ${fontFamily};">
                      DANA
                    </h3>
                    <p id="dana-number" style="font-size: ${baseSize * 1.125}px; font-weight: bold; font-family: ${fontFamily};">
                      ${config.dana_number || defaultConfig.dana_number}
                    </p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Order Button -->
            <div class="text-center mt-8">
              <a href="https://wa.me/${(config.phone_number || defaultConfig.phone_number).replace(/[^0-9]/g, '')}" target="_blank" rel="noopener noreferrer" style="display: inline-block; background-color: ${primaryColor}; color: white; padding: 1rem 3rem; border-radius: 8px; font-size: ${baseSize * 1.125}px; font-weight: 600; text-decoration: none; transition: all 0.3s ease; font-family: ${fontFamily};" onmouseover="this.style.opacity='0.9'; this.style.transform='translateY(-2px)'" onmouseout="this.style.opacity='1'; this.style.transform='translateY(0)'">
                💬 Pesan Sekarang via WhatsApp
              </a>
            </div>
          </div>
        </section>

        <!-- Footer -->
        <footer class="w-full py-6" style="background-color: ${textColor}; color: ${surfaceColor};">
          <div class="max-w-6xl mx-auto px-6 text-center">
            <p id="footer-text" style="font-size: ${baseSize * 0.875}px; font-family: ${fontFamily};">
              ${config.footer_text || defaultConfig.footer_text}
            </p>
          </div>
        </footer>
      `;
    }

    function mapToCapabilities(config) {
      return {
        recolorables: [
          {
            get: () => config.background_color || defaultConfig.background_color,
            set: (value) => {
              config.background_color = value;
              window.elementSdk.setConfig({ background_color: value });
            }
          },
          {
            get: () => config.surface_color || defaultConfig.surface_color,
            set: (value) => {
              config.surface_color = value;
              window.elementSdk.setConfig({ surface_color: value });
            }
          },
          {
            get: () => config.text_color || defaultConfig.text_color,
            set: (value) => {
              config.text_color = value;
              window.elementSdk.setConfig({ text_color: value });
            }
          },
          {
            get: () => config.primary_action_color || defaultConfig.primary_action_color,
            set: (value) => {
              config.primary_action_color = value;
              window.elementSdk.setConfig({ primary_action_color: value });
            }
          },
          {
            get: () => config.secondary_action_color || defaultConfig.secondary_action_color,
            set: (value) => {
              config.secondary_action_color = value;
              window.elementSdk.setConfig({ secondary_action_color: value });
            }
          }
        ],
        borderables: [],
        fontEditable: {
          get: () => config.font_family || defaultConfig.font_family,
          set: (value) => {
            config.font_family = value;
            window.elementSdk.setConfig({ font_family: value });
          }
        },
        fontSizeable: {
          get: () => config.font_size || defaultConfig.font_size,
          set: (value) => {
            config.font_size = value;
            window.elementSdk.setConfig({ font_size: value });
          }
        }
      };
    }

    function mapToEditPanelValues(config) {
      return new Map([
        ["store_name", config.store_name || defaultConfig.store_name],
        ["tagline", config.tagline || defaultConfig.tagline],
        ["product1_name", config.product1_name || defaultConfig.product1_name],
        ["product1_price", config.product1_price || defaultConfig.product1_price],
        ["product2_name", config.product2_name || defaultConfig.product2_name],
        ["product2_price", config.product2_price || defaultConfig.product2_price],
        ["product3_name", config.product3_name || defaultConfig.product3_name],
        ["product3_price", config.product3_price || defaultConfig.product3_price],
        ["phone_number", config.phone_number || defaultConfig.phone_number],
        ["bank_name", config.bank_name || defaultConfig.bank_name],
        ["account_number", config.account_number || defaultConfig.account_number],
        ["account_holder", config.account_holder || defaultConfig.account_holder],
        ["dana_number", config.dana_number || defaultConfig.dana_number],
        ["footer_text", config.footer_text || defaultConfig.footer_text]
      ]);
    }

    if (window.elementSdk) {
      window.elementSdk.init({
        defaultConfig,
        onConfigChange,
        mapToCapabilities,
        mapToEditPanelValues
      });
    }
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9a7b0abd83b0ce6d',t:'MTc2NDY4MDc5MC4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
