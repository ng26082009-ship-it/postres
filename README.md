```html
<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dulce Encanto | Haute Pâtisserie & Repostería de Autor</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Cormorant Garamond & Plus Jakarta Sans -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,600;0,700;1,600&family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Plus Jakarta Sans', 'sans-serif'],
                        serif: ['Cormorant Garamond', 'serif'],
                    },
                    colors: {
                        cream: '#FAF7F2',
                        sand: '#F3ECE1',
                        rosePastel: '#FCE7F3',
                        berry: '#881337',
                        berryDark: '#4C0519',
                        cocoa: '#271714',
                        gold: '#B45309',
                        goldLight: '#F59E0B'
                    }
                }
            }
        }
    </script>
    <style>
        @keyframes fadeInScale {
            from { opacity: 0; transform: scale(0.96) translateY(8px); }
            to { opacity: 1; transform: scale(1) translateY(0); }
        }
        .animate-modal {
            animation: fadeInScale 0.25s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: #FAF7F2; }
        ::-webkit-scrollbar-thumb { background: #D6CCC2; border-radius: 9999px; }
        ::-webkit-scrollbar-thumb:hover { background: #881337; }
    </style>
</head>
<body class="bg-cream text-cocoa font-sans antialiased selection:bg-berry selection:text-white">

    <!-- Contenedor de Notificaciones Toast -->
    <div id="toast-container" class="fixed bottom-6 right-6 z-50 flex flex-col gap-2.5 pointer-events-none"></div>

    <!-- ===================================================================== -->
    <!-- MODAL 1: VISTA DE PRODUCTO ULTRA DETALLADA (5 FOTOS + TABS + EXTRAS)  -->
    <!-- ===================================================================== -->
    <div id="detail-modal" class="fixed inset-0 z-50 hidden bg-cocoa/80 backdrop-blur-md flex items-center justify-center p-2 sm:p-5 overflow-y-auto">
        <div class="bg-white rounded-[2rem] max-w-5xl w-full overflow-hidden shadow-2xl animate-modal my-auto border border-stone-200">
            <div id="detail-modal-content"></div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODAL LIGHTBOX: VISOR AMPLIADO DE GALERÍA DEL ATELIER                 -->
    <!-- ===================================================================== -->
    <div id="lightbox-modal" class="fixed inset-0 z-50 hidden bg-cocoa/85 backdrop-blur-md flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-3xl w-full overflow-hidden shadow-2xl animate-modal relative">
            <button onclick="closeModal('lightbox-modal')" class="absolute top-4 right-4 z-10 w-10 h-10 rounded-full bg-white/90 text-cocoa flex items-center justify-center shadow-md hover:bg-white">
                <i data-lucide="x" class="w-5 h-5"></i>
            </button>
            <div id="lightbox-content"></div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODAL EXPANDIBLE: CATÁLOGO DE EVENTOS, BODAS Y MESAS DE POSTRES       -->
    <!-- ===================================================================== -->
    <div id="events-modal" class="fixed inset-0 z-50 hidden bg-cocoa/75 backdrop-blur-sm flex items-center justify-center p-4 overflow-y-auto">
        <div class="bg-white rounded-3xl max-w-4xl w-full overflow-hidden shadow-2xl animate-modal my-auto">
            <div class="p-6 sm:p-8 bg-cream border-b border-stone-200 flex justify-between items-center">
                <div>
                    <span class="text-[11px] font-bold uppercase tracking-widest text-berry">Servicio Concierge para Celebraciones</span>
                    <h3 class="font-serif text-3xl font-bold text-cocoa">Mesas de Postres y Pasteles de Gala</h3>
                </div>
                <button onclick="closeModal('events-modal')" class="p-2.5 rounded-full bg-white border border-stone-200 text-cocoa hover:bg-stone-100">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <div class="p-6 sm:p-8 space-y-6 max-h-[75vh] overflow-y-auto">
                <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
                    <div class="rounded-2xl overflow-hidden border border-stone-200 bg-cream/50 flex flex-col justify-between">
                        <div>
                            <img src="https://images.unsplash.com/photo-1535254973040-607b474cb50d?auto=format&fit=crop&w=700&q=85" alt="Pastel de Boda" class="w-full h-44 object-cover">
                            <div class="p-4 space-y-2">
                                <span class="text-[10px] font-bold uppercase px-2.5 py-0.5 rounded-full bg-amber-100 text-gold">50 - 80 Invitados</span>
                                <h4 class="font-serif text-xl font-bold text-cocoa">Paquete Petit Celebración</h4>
                                <p class="text-xs text-stone-600">Pastel principal de 2 pisos decorado con flores naturales + 40 petits gâteaux surtidos.</p>
                            </div>
                        </div>
                        <div class="p-4 pt-0">
                            <p class="font-bold text-berry text-sm mb-2">Desde $3,450 MXN</p>
                            <button onclick="closeModal('events-modal'); showToast('Solicitud de cotización Petit Celebración iniciada.');" class="w-full py-2.5 rounded-xl bg-cocoa text-white text-xs font-bold hover:bg-berry transition-colors">Solicitar Cotización</button>
                        </div>
                    </div>

                    <div class="rounded-2xl overflow-hidden border-2 border-berry bg-rosePastel/15 flex flex-col justify-between">
                        <div>
                            <img src="https://images.unsplash.com/photo-1464349095431-e9a21285b5f3?auto=format&fit=crop&w=700&q=85" alt="Mesa de Postres Gala" class="w-full h-44 object-cover">
                            <div class="p-4 space-y-2">
                                <span class="text-[10px] font-bold uppercase px-2.5 py-0.5 rounded-full bg-berry text-white">100 - 150 Invitados</span>
                                <h4 class="font-serif text-xl font-bold text-cocoa">Mesa Imperial Boutique</h4>
                                <p class="text-xs text-stone-600">Montaje completo con bases de mármol y latón, 120 bocados de alta repostería y pastel de corte.</p>
                            </div>
                        </div>
                        <div class="p-4 pt-0">
                            <p class="font-bold text-berry text-sm mb-2">Desde $6,800 MXN</p>
                            <button onclick="closeModal('events-modal'); showToast('Solicitud de Mesa Imperial Boutique enviada.');" class="w-full py-2.5 rounded-xl bg-berry text-white text-xs font-bold hover:bg-berryDark transition-colors">Reservar Fecha</button>
                        </div>
                    </div>

                    <div class="rounded-2xl overflow-hidden border border-stone-200 bg-cream/50 flex flex-col justify-between">
                        <div>
                            <img src="https://images.unsplash.com/photo-1558326567-98ae2405596b?auto=format&fit=crop&w=700&q=85" alt="Regalos Corporativos" class="w-full h-44 object-cover">
                            <div class="p-4 space-y-2">
                                <span class="text-[10px] font-bold uppercase px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-800">Corporativo / VIP</span>
                                <h4 class="font-serif text-xl font-bold text-cocoa">Cajas de Regalo con Logo</h4>
                                <p class="text-xs text-stone-600">Coffrets de macarons y trufas belgas con sello comestible de tu empresa o iniciales de boda.</p>
                            </div>
                        </div>
                        <div class="p-4 pt-0">
                            <p class="font-bold text-berry text-sm mb-2">Desde $240 MXN / caja</p>
                            <button onclick="closeModal('events-modal'); showToast('Catálogo corporativo listo para personalizar.');" class="w-full py-2.5 rounded-xl bg-cocoa text-white text-xs font-bold hover:bg-berry transition-colors">Cotizar Lote</button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODAL 2: LISTA DE DESEOS (FAVORITOS)                                  -->
    <!-- ===================================================================== -->
    <div id="wishlist-modal" class="fixed inset-0 z-50 hidden bg-cocoa/70 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-md w-full p-6 sm:p-7 shadow-2xl animate-modal relative">
            <div class="flex justify-between items-center pb-4 border-b border-stone-100">
                <div class="flex items-center gap-2">
                    <i data-lucide="heart" class="w-5 h-5 text-berry fill-current"></i>
                    <h3 class="font-serif text-2xl font-bold text-cocoa">Mis Postres Favoritos</h3>
                </div>
                <button onclick="closeModal('wishlist-modal')" class="p-2 rounded-full text-stone-400 hover:bg-stone-100">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <div id="wishlist-items-container" class="py-4 max-h-80 overflow-y-auto space-y-3"></div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODAL 3: INICIO DE SESIÓN, REGISTRO E HISTORIAL DE PEDIDOS            -->
    <!-- ===================================================================== -->
    <div id="auth-modal" class="fixed inset-0 z-50 hidden bg-cocoa/70 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-md w-full p-6 sm:p-8 shadow-2xl relative animate-modal">
            <button onclick="closeModal('auth-modal')" class="absolute top-5 right-5 p-2 rounded-full text-stone-400 hover:bg-stone-100 hover:text-cocoa">
                <i data-lucide="x" class="w-5 h-5"></i>
            </button>

            <div id="auth-form-view">
                <div class="text-center mb-6">
                    <div class="w-12 h-12 bg-sand text-berry rounded-2xl flex items-center justify-center mx-auto mb-3 border border-amber-200/60">
                        <i data-lucide="crown" class="w-6 h-6"></i>
                    </div>
                    <h3 id="auth-title" class="font-serif text-2xl font-bold text-cocoa">Acceso VIP Dulce Encanto</h3>
                    <p class="text-xs text-stone-500 mt-1">Gestiona tus pedidos, facturas y recompensas</p>
                </div>

                <div class="grid grid-cols-2 gap-2 p-1 bg-sand rounded-xl mb-6">
                    <button type="button" id="tab-login" onclick="switchAuthMode('login')" class="py-2 rounded-lg text-xs font-bold bg-white text-cocoa shadow-sm transition-all">Iniciar Sesión</button>
                    <button type="button" id="tab-register" onclick="switchAuthMode('register')" class="py-2 rounded-lg text-xs font-bold text-stone-500 hover:text-cocoa transition-all">Crear Cuenta</button>
                </div>

                <form onsubmit="handleAuthSubmit(event)" class="space-y-4">
                    <div id="field-name" class="hidden">
                        <label class="block text-[11px] font-bold uppercase tracking-wider text-stone-500 mb-1">Nombre Completo</label>
                        <input type="text" id="auth-name" placeholder="Ej. Sofía Mendoza" class="w-full px-4 py-3 rounded-xl border border-stone-200 focus:outline-none focus:border-berry text-sm">
                    </div>
                    <div>
                        <label class="block text-[11px] font-bold uppercase tracking-wider text-stone-500 mb-1">Correo Electrónico</label>
                        <input type="email" id="auth-email" required placeholder="cliente@ejemplo.com" class="w-full px-4 py-3 rounded-xl border border-stone-200 focus:outline-none focus:border-berry text-sm">
                    </div>
                    <div>
                        <label class="block text-[11px] font-bold uppercase tracking-wider text-stone-500 mb-1">Contraseña</label>
                        <input type="password" id="auth-password" required placeholder="••••••••" class="w-full px-4 py-3 rounded-xl border border-stone-200 focus:outline-none focus:border-berry text-sm">
                    </div>
                    <button type="submit" id="auth-submit-btn" class="w-full py-3.5 rounded-xl bg-cocoa text-white font-semibold text-sm hover:bg-berry transition-colors shadow-lg">
                        Entrar a mi Cuenta
                    </button>
                </form>
            </div>

            <div id="auth-profile-view" class="hidden space-y-5">
                <div class="flex items-center gap-4 pb-4 border-b border-stone-100">
                    <div class="w-14 h-14 bg-berry text-white rounded-2xl flex items-center justify-center text-xl font-serif font-bold shadow-md" id="profile-avatar">U</div>
                    <div>
                        <span class="text-[10px] font-bold uppercase tracking-widest text-gold bg-amber-50 px-2 py-0.5 rounded-full">Miembro Gold</span>
                        <h3 class="font-serif text-xl font-bold text-cocoa" id="profile-name">Usuario</h3>
                        <p class="text-xs text-stone-500" id="profile-email">correo@ejemplo.com</p>
                    </div>
                </div>

                <div>
                    <h4 class="text-xs font-bold uppercase tracking-wider text-stone-400 mb-2.5">Historial de Pedidos Recientes</h4>
                    <div id="user-orders-list" class="space-y-2 max-h-44 overflow-y-auto text-xs">
                        <p class="text-stone-400 italic py-3 text-center bg-cream rounded-xl">Aún no has realizado pedidos en esta sesión.</p>
                    </div>
                </div>

                <button onclick="logoutUser()" class="w-full py-3 rounded-xl border border-red-200 text-red-600 font-semibold text-xs hover:bg-red-50 transition-colors">
                    Cerrar Sesión Segura
                </button>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODAL 4: BOLSA DE COMPRAS, CUPONES Y PASARELA DE PAGO                 -->
    <!-- ===================================================================== -->
    <div id="cart-modal" class="fixed inset-0 z-50 hidden bg-cocoa/70 backdrop-blur-sm flex items-center justify-end">
        <div class="bg-white h-full w-full max-w-lg flex flex-col shadow-2xl">
            
            <div class="p-5 sm:p-6 border-b border-stone-100 flex justify-between items-center bg-cream">
                <div class="flex items-center gap-2.5">
                    <i data-lucide="shopping-bag" class="w-5 h-5 text-berry"></i>
                    <h3 class="font-serif text-2xl font-bold text-cocoa" id="cart-drawer-title">Tu Bolsa Boutique</h3>
                </div>
                <button onclick="closeModal('cart-modal')" class="p-2 rounded-full text-stone-400 hover:bg-stone-200 hover:text-cocoa">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <div class="px-6 py-3 bg-sand/70 border-b border-stone-200/60">
                <p id="free-shipping-text" class="text-xs font-semibold text-cocoa mb-1.5">Agrega $650 MXN para obtener envío refrigerado GRATIS</p>
                <div class="w-full h-2 bg-stone-200 rounded-full overflow-hidden">
                    <div id="free-shipping-bar" class="h-full bg-gradient-to-r from-berry to-goldLight transition-all duration-500" style="width: 0%"></div>
                </div>
            </div>

            <div id="cart-step-items" class="flex-1 flex flex-col overflow-hidden">
                <div id="cart-items-container" class="flex-1 overflow-y-auto p-6 space-y-4"></div>

                <div class="p-6 border-t border-stone-100 bg-cream space-y-4">
                    <div class="flex gap-2">
                        <input type="text" id="coupon-input" placeholder="Código promocional (ej. DULCE15)" class="flex-1 px-3.5 py-2 rounded-xl bg-white border border-stone-200 text-xs uppercase focus:outline-none focus:border-berry">
                        <button type="button" onclick="applyCoupon()" class="px-4 py-2 rounded-xl bg-cocoa text-white text-xs font-bold hover:bg-berry transition-colors">Aplicar</button>
                    </div>

                    <div class="space-y-1.5 text-xs">
                        <div class="flex justify-between text-stone-500">
                            <span>Subtotal</span>
                            <span id="cart-subtotal">$0.00 MXN</span>
                        </div>
                        <div id="discount-row" class="hidden flex justify-between text-emerald-700 font-semibold">
                            <span>Descuento Cupón (15%)</span>
                            <span id="cart-discount">-$0.00 MXN</span>
                        </div>
                        <div class="flex justify-between text-stone-500">
                            <span>Envío Refrigerado (4 °C)</span>
                            <span id="cart-shipping">$85.00 MXN</span>
                        </div>
                        <div class="flex justify-between text-base font-bold text-cocoa pt-2 border-t border-stone-200">
                            <span>Total a Pagar</span>
                            <span id="cart-total" class="text-berry">$0.00 MXN</span>
                        </div>
                    </div>

                    <button id="btn-proceed-checkout" onclick="goToCheckout()" class="w-full py-3.5 rounded-xl bg-berry text-white font-semibold text-sm hover:bg-berryDark transition-all flex items-center justify-center gap-2 shadow-lg shadow-berry/20">
                        <span>Continuar al Pago</span>
                        <i data-lucide="arrow-right" class="w-4 h-4"></i>
                    </button>
                </div>
            </div>

            <div id="cart-step-payment" class="hidden flex-1 flex flex-col overflow-y-auto p-6 space-y-5">
                <button onclick="backToCart()" class="inline-flex items-center gap-1.5 text-xs font-bold text-berry hover:underline">
                    <i data-lucide="arrow-left" class="w-3.5 h-3.5"></i> Modificar productos o cupón
                </button>

                <div>
                    <h4 class="font-serif text-xl font-bold text-cocoa">Método de Pago</h4>
                    <p class="text-xs text-stone-500">Selecciona cómo deseas liquidar tu orden.</p>
                </div>

                <div class="grid grid-cols-3 gap-2">
                    <button type="button" onclick="selectPaymentMethod('card')" id="pay-tab-card" class="pay-method-btn p-3 rounded-2xl border-2 border-berry bg-rosePastel/30 text-center flex flex-col items-center gap-1">
                        <i data-lucide="credit-card" class="w-5 h-5 text-berry"></i>
                        <span class="text-xs font-bold text-cocoa">Tarjeta</span>
                    </button>
                    <button type="button" onclick="selectPaymentMethod('transfer')" id="pay-tab-transfer" class="pay-method-btn p-3 rounded-2xl border border-stone-200 text-center flex flex-col items-center gap-1 hover:border-berry">
                        <i data-lucide="landmark" class="w-5 h-5 text-stone-600"></i>
                        <span class="text-xs font-bold text-cocoa">SPEI</span>
                    </button>
                    <button type="button" onclick="selectPaymentMethod('cash')" id="pay-tab-cash" class="pay-method-btn p-3 rounded-2xl border border-stone-200 text-center flex flex-col items-center gap-1 hover:border-berry">
                        <i data-lucide="banknote" class="w-5 h-5 text-stone-600"></i>
                        <span class="text-xs font-bold text-cocoa">Contra Entrega</span>
                    </button>
                </div>

                <form onsubmit="processPayment(event)" class="space-y-4">
                    <div class="space-y-2.5 pb-4 border-b border-stone-100">
                        <p class="text-[11px] font-bold uppercase tracking-wider text-stone-400">Datos de Recepción</p>
                        <input type="text" id="checkout-address" required placeholder="Calle, Número Exterior/Interior, Colonia" class="w-full px-3.5 py-2.5 rounded-xl border border-stone-200 text-xs focus:outline-none focus:border-berry">
                        <div class="grid grid-cols-2 gap-2">
                            <input type="text" required placeholder="Teléfono WhatsApp" class="w-full px-3.5 py-2.5 rounded-xl border border-stone-200 text-xs focus:outline-none focus:border-berry">
                            <select class="w-full px-3 py-2.5 rounded-xl border border-stone-200 text-xs bg-white focus:outline-none focus:border-berry">
                                <option>Entrega Hoy (14:00 - 18:00)</option>
                                <option>Mañana Matutino (10:00 - 13:00)</option>
                                <option>Mañana Vespertino (15:00 - 19:00)</option>
                            </select>
                        </div>
                    </div>

                    <div id="payment-fields-card" class="space-y-3">
                        <div>
                            <label class="block text-[11px] font-bold uppercase text-stone-500 mb-1">Titular de la Tarjeta</label>
                            <input type="text" placeholder="Nombre como aparece en el plástico" class="w-full px-3.5 py-2.5 rounded-xl border border-stone-200 text-xs focus:outline-none focus:border-berry">
                        </div>
                        <div>
                            <label class="block text-[11px] font-bold uppercase text-stone-500 mb-1">Número de Tarjeta</label>
                            <input type="text" maxlength="19" placeholder="4555 •••• •••• 9012" class="w-full px-3.5 py-2.5 rounded-xl border border-stone-200 text-xs focus:outline-none focus:border-berry">
                        </div>
                        <div class="grid grid-cols-2 gap-3">
                            <div>
                                <label class="block text-[11px] font-bold uppercase text-stone-500 mb-1">Vencimiento</label>
                                <input type="text" maxlength="5" placeholder="MM/AA" class="w-full px-3.5 py-2.5 rounded-xl border border-stone-200 text-xs focus:outline-none focus:border-berry">
                            </div>
                            <div>
                                <label class="block text-[11px] font-bold uppercase text-stone-500 mb-1">CVV</label>
                                <input type="password" maxlength="4" placeholder="123" class="w-full px-3.5 py-2.5 rounded-xl border border-stone-200 text-xs focus:outline-none focus:border-berry">
                            </div>
                        </div>
                    </div>

                    <div id="payment-fields-transfer" class="hidden p-4 rounded-2xl bg-cream border border-stone-200 space-y-2 text-xs">
                        <p class="font-bold text-cocoa">Transferencia Interbancaria SPEI</p>
                        <p class="text-stone-600">Banco: <strong>BBVA Bancomer</strong></p>
                        <p class="text-stone-600">Beneficiario: <strong>Dulce Encanto Repostería S.A.</strong></p>
                        <p class="text-stone-600 font-mono bg-white p-2 rounded-lg border border-stone-200 select-all">CLABE: 012180015489234561</p>
                    </div>

                    <div id="payment-fields-cash" class="hidden p-4 rounded-2xl bg-cream border border-stone-200 text-xs text-stone-600">
                        <p class="font-bold text-cocoa mb-1">Pago en Efectivo o Terminal Móvil</p>
                        <p>Nuestro repartidor llevará terminal bancaria inalámbrica o cambio exacto al entregar tu postre refrigerado.</p>
                    </div>

                    <button type="submit" class="w-full py-4 rounded-xl bg-berry text-white font-bold text-sm hover:bg-berryDark transition-all shadow-lg flex items-center justify-center gap-2">
                        <i data-lucide="lock" class="w-4 h-4"></i>
                        <span id="confirm-pay-btn-text">Confirmar y Pagar Pedido</span>
                    </button>
                </form>
            </div>

            <div id="cart-step-receipt" class="hidden flex-1 flex flex-col overflow-y-auto p-6 justify-between bg-cream">
                <div id="receipt-content" class="bg-white rounded-3xl p-6 border border-stone-200 shadow-sm space-y-4 text-xs"></div>
                <div class="pt-4 space-y-2">
                    <button onclick="window.print()" class="w-full py-3 rounded-xl border border-cocoa text-cocoa font-bold text-xs hover:bg-stone-100 flex items-center justify-center gap-2">
                        <i data-lucide="printer" class="w-4 h-4"></i> Imprimir Comprobante
                    </button>
                    <button onclick="resetAfterOrder()" class="w-full py-3.5 rounded-xl bg-berry text-white font-bold text-xs hover:bg-berryDark">
                        Seguir Explorando Postres
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- BARRA PROMOCIONAL SUPERIOR                                            -->
    <!-- ===================================================================== -->
    <div class="bg-cocoa text-cream text-[11px] sm:text-xs py-2 px-4 text-center font-medium tracking-wide">
        <span>✨ Envío refrigerado GRATIS en compras mayores a $650 MXN • Usa el código </span>
        <button onclick="copyPromoCode('DULCE15')" class="underline font-bold text-amber-300 hover:text-white ml-1" title="Clic para copiar">DULCE15</button>
        <span> para 15% de descuento</span>
    </div>

    <!-- ===================================================================== -->
    <!-- ENCABEZADO Y NAVEGACIÓN PRINCIPAL                                     -->
    <!-- ===================================================================== -->
    <header class="sticky top-0 z-40 bg-cream/90 backdrop-blur-md border-b border-stone-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between gap-4">
            
            <a href="#inicio" class="flex items-center gap-3 group shrink-0">
                <div class="w-11 h-11 rounded-2xl bg-berry text-white flex items-center justify-center shadow-md group-hover:scale-105 transition-transform">
                    <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
                        <path d="M12 3c1.5 2 3 3.5 3 5.5a3 3 0 1 1-6 0c0-2 1.5-3.5 3-5.5Z"/>
                        <path d="M5 12h14l-1.5 8h-11L5 12Z"/>
                        <path d="M4 12c0-1.5 2-2.5 4-2.5s3 1 4 1 2-1 4-1 4 1 4 2.5"/>
                    </svg>
                </div>
                <div>
                    <span class="font-serif text-2xl font-bold tracking-tight text-cocoa block leading-none">Dulce Encanto</span>
                    <span class="text-[10px] uppercase tracking-[0.22em] text-gold font-bold">Haute Pâtisserie</span>
                </div>
            </a>

            <nav class="hidden lg:flex items-center gap-7 text-xs font-bold uppercase tracking-wider text-stone-600">
                <a href="#inicio" class="hover:text-berry transition-colors">Inicio</a>
                <a href="#catalogo" class="hover:text-berry transition-colors">Colección</a>
                <a href="#galeria" class="hover:text-berry transition-colors">Galería Atelier</a>
                <a href="#calidad" class="hover:text-berry transition-colors">Ingredientes</a>
                <a href="#contacto" class="hover:text-berry transition-colors">Contacto</a>
            </nav>

            <div class="flex items-center gap-2 sm:gap-3">
                <button onclick="openModal('wishlist-modal')" class="relative p-2.5 rounded-full bg-white border border-stone-200 text-cocoa hover:border-berry hover:text-berry transition-colors" title="Mis Favoritos">
                    <i data-lucide="heart" class="w-4 h-4"></i>
                    <span id="wishlist-badge" class="absolute -top-1 -right-1 w-4 h-4 rounded-full bg-gold text-white text-[10px] font-bold flex items-center justify-center">0</span>
                </button>

                <button onclick="openModal('auth-modal')" class="flex items-center gap-2 px-3.5 py-2.5 rounded-full bg-white border border-stone-200 text-cocoa text-xs font-bold hover:border-berry transition-colors">
                    <i data-lucide="user" class="w-4 h-4 text-berry"></i>
                    <span id="user-display-name" class="hidden sm:inline">Acceso VIP</span>
                </button>

                <button onclick="openModal('cart-modal')" class="relative flex items-center gap-2 px-4 py-2.5 rounded-full bg-berry text-white text-xs font-bold hover:bg-berryDark transition-all shadow-md shadow-berry/20">
                    <i data-lucide="shopping-bag" class="w-4 h-4"></i>
                    <span class="hidden sm:inline">Bolsa</span>
                    <span id="cart-badge" class="px-1.5 py-0.5 rounded-full bg-white text-berry text-[10px] font-extrabold">0</span>
                </button>

                <button onclick="toggleMobileMenu()" class="lg:hidden p-2.5 rounded-xl bg-white border border-stone-200 text-cocoa">
                    <i data-lucide="menu" class="w-5 h-5"></i>
                </button>
            </div>
        </div>

        <div id="mobile-menu" class="hidden lg:hidden bg-white border-b border-stone-200 px-6 py-4 space-y-3 text-xs font-bold uppercase tracking-wider text-cocoa">
            <a href="#inicio" onclick="toggleMobileMenu()" class="block py-1.5 hover:text-berry">Inicio</a>
            <a href="#catalogo" onclick="toggleMobileMenu()" class="block py-1.5 hover:text-berry">Colección de Postres</a>
            <a href="#galeria" onclick="toggleMobileMenu()" class="block py-1.5 hover:text-berry">Galería del Atelier</a>
            <a href="#calidad" onclick="toggleMobileMenu()" class="block py-1.5 hover:text-berry">Estándares de Calidad</a>
            <a href="#contacto" onclick="toggleMobileMenu()" class="block py-1.5 hover:text-berry">Ubicación y Redes</a>
        </div>
    </header>

    <!-- ===================================================================== -->
    <!-- SECCIÓN 1: HERO EDITORIAL DE LUJO                                     -->
    <!-- ===================================================================== -->
    <section id="inicio" class="relative overflow-hidden py-12 sm:py-20 lg:py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
            
            <div class="lg:col-span-6 space-y-6">
                <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-sand border border-amber-200/70 text-gold text-xs font-bold">
                    <i data-lucide="sparkles" class="w-3.5 h-3.5"></i>
                    <span>Alta Repostería Artesanal • Horneado Diario</span>
                </div>

                <h1 class="font-serif text-4xl sm:text-6xl font-bold text-cocoa leading-[1.08]">
                    El arte de endulzar tus momentos <span class="italic text-berry">inolvidables</span>.
                </h1>

                <p class="text-sm sm:text-base text-stone-600 leading-relaxed max-w-xl">
                    Creamos pasteles de autor, tartas francesas y petits gâteaux con cacao belga al 70%, vainilla natural de Papantla y fruta fresca seleccionada cada mañana. Sin conservadores ni grasas hidrogenadas.
                </p>

                <div class="flex flex-wrap items-center gap-3.5 pt-2">
                    <a href="#catalogo" class="px-7 py-4 rounded-2xl bg-berry text-white text-xs sm:text-sm font-bold hover:bg-berryDark transition-all shadow-xl shadow-berry/20 flex items-center gap-2">
                        <span>Explorar Colección</span>
                        <i data-lucide="arrow-down-right" class="w-4 h-4"></i>
                    </a>
                    <button onclick="openModal('events-modal')" class="px-6 py-4 rounded-2xl bg-white border border-stone-300 text-cocoa text-xs sm:text-sm font-bold hover:border-berry hover:text-berry transition-all flex items-center gap-2">
                        <i data-lucide="calendar-heart" class="w-4 h-4 text-berry"></i>
                        <span>Mesas de Postres y Bodas</span>
                    </button>
                </div>

                <div class="grid grid-cols-3 gap-4 pt-6 border-t border-stone-200/80">
                    <div>
                        <p class="font-serif text-2xl sm:text-3xl font-bold text-cocoa">100%</p>
                        <p class="text-[11px] text-stone-500">Ingredientes Naturales</p>
                    </div>
                    <div>
                        <p class="font-serif text-2xl sm:text-3xl font-bold text-cocoa">4 °C</p>
                        <p class="text-[11px] text-stone-500">Entrega Refrigerada</p>
                    </div>
                    <div>
                        <p class="font-serif text-2xl sm:text-3xl font-bold text-cocoa">4.9 ★</p>
                        <p class="text-[11px] text-stone-500">+2,400 Clientes Felices</p>
                    </div>
                </div>
            </div>

            <div class="lg:col-span-6 relative">
                <div class="relative rounded-[2.5rem] overflow-hidden shadow-2xl border-4 border-white aspect-[4/3]">
                    <img src="https://images.unsplash.com/photo-1578985545062-69928b1d9587?auto=format&fit=crop&w=1100&q=85" alt="Pastel Artesanal Dulce Encanto" class="w-full h-full object-cover">
                    <div class="absolute inset-0 bg-gradient-to-t from-cocoa/60 via-transparent to-transparent"></div>
                    <div class="absolute bottom-5 left-5 right-5 bg-white/95 backdrop-blur-md p-4 rounded-2xl flex items-center justify-between shadow-lg">
                        <div>
                            <span class="text-[10px] font-bold uppercase tracking-wider text-berry">Creación Destacada</span>
                            <p class="font-serif text-lg font-bold text-cocoa">Selva Negra Imperial 70% Cacao</p>
                        </div>
                        <button onclick="openProductDetail(1)" class="px-4 py-2 rounded-xl bg-cocoa text-white text-xs font-bold hover:bg-berry transition-colors">
                            Ver Galería
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ===================================================================== -->
    <!-- SECCIÓN 2: CATÁLOGO INTERACTIVO CON BUSCADOR Y FILTROS                -->
    <!-- ===================================================================== -->
    <section id="catalogo" class="py-16 bg-white border-y border-stone-200/70">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-10">
            
            <div class="flex flex-col md:flex-row md:items-end justify-between gap-6">
                <div>
                    <span class="text-xs font-bold uppercase tracking-widest text-berry">Carta de Temporada</span>
                    <h2 class="font-serif text-3xl sm:text-5xl font-bold text-cocoa mt-1">Nuestras Creaciones</h2>
                    <p class="text-xs sm:text-sm text-stone-500 mt-2">Haz clic en <strong>"Ver Galería y Ficha"</strong> en cualquier postre para ver todas sus fotos, ingredientes, tabla nutricional y personalizarlo.</p>
                </div>

                <div class="flex flex-col sm:flex-row gap-3">
                    <div class="relative">
                        <i data-lucide="search" class="w-4 h-4 text-stone-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                        <input type="text" id="search-input" oninput="applyFilters()" placeholder="Buscar sabor, cacao, pistache..." class="pl-10 pr-4 py-2.5 rounded-xl border border-stone-200 bg-cream text-xs w-full sm:w-64 focus:outline-none focus:border-berry">
                    </div>
                    <select id="sort-select" onchange="applyFilters()" class="px-4 py-2.5 rounded-xl border border-stone-200 bg-cream text-xs font-semibold text-cocoa focus:outline-none focus:border-berry">
                        <option value="featured">Ordenar: Destacados</option>
                        <option value="price-asc">Precio: Menor a Mayor</option>
                        <option value="price-desc">Precio: Mayor a Menor</option>
                    </select>
                </div>
            </div>

            <div class="flex flex-wrap gap-2">
                <button onclick="setCategoryFilter('all', this)" class="cat-btn px-5 py-2.5 rounded-full text-xs font-bold bg-cocoa text-white transition-all">Todos (8)</button>
                <button onclick="setCategoryFilter('pasteles', this)" class="cat-btn px-5 py-2.5 rounded-full text-xs font-bold bg-cream text-stone-600 hover:bg-sand transition-all">Pasteles de Autor</button>
                <button onclick="setCategoryFilter('tartas', this)" class="cat-btn px-5 py-2.5 rounded-full text-xs font-bold bg-cream text-stone-600 hover:bg-sand transition-all">Tartas Francesas</button>
                <button onclick="setCategoryFilter('individuales', this)" class="cat-btn px-5 py-2.5 rounded-full text-xs font-bold bg-cream text-stone-600 hover:bg-sand transition-all">Petits Gâteaux & Regalos</button>
            </div>

            <div id="products-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6"></div>
        </div>
    </section>

    <!-- ===================================================================== -->
    <!-- SECCIÓN 3: GALERÍA VISUAL DEL ATELIER (CON VISOR LIGHTBOX)            -->
    <!-- ===================================================================== -->
    <section id="galeria" class="py-16 bg-cream">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
            <div class="text-center max-w-2xl mx-auto">
                <span class="text-xs font-bold uppercase tracking-widest text-gold">Detrás de Escena</span>
                <h2 class="font-serif text-3xl sm:text-5xl font-bold text-cocoa mt-1">Galería del Atelier</h2>
                <p class="text-xs sm:text-sm text-stone-600 mt-2">Selecciona cualquier fotografía para conocer nuestro proceso artesanal, materias primas y montajes de gala.</p>
            </div>

            <div id="atelier-gallery-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5"></div>
        </div>
    </section>

    <!-- ===================================================================== -->
    <!-- SECCIÓN 4: TRANSPARENCIA DE INGREDIENTES Y FAQ DESPLEGABLE            -->
    <!-- ===================================================================== -->
    <section id="calidad" class="py-16 bg-white border-t border-stone-200/70">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <div class="lg:col-span-5 space-y-5">
                <span class="text-xs font-bold uppercase tracking-widest text-berry">Compromiso Explícito</span>
                <h2 class="font-serif text-3xl sm:text-4xl font-bold text-cocoa">Ingredientes Reales, Etiquetado Claro</h2>
                <p class="text-xs sm:text-sm text-stone-600 leading-relaxed">
                    En <strong>Dulce Encanto</strong> cada postre incluye su ficha técnica completa con alérgenos, gramaje exacto, calorías y fecha de elaboración.
                </p>

                <div class="space-y-3 pt-2">
                    <div class="p-4 rounded-2xl bg-cream border border-stone-200/80 flex items-start gap-3.5">
                        <div class="w-10 h-10 rounded-xl bg-berry/10 text-berry flex items-center justify-center shrink-0">
                            <i data-lucide="shield-check" class="w-5 h-5"></i>
                        </div>
                        <div>
                            <h4 class="font-bold text-xs text-cocoa">Cero Grasas Vegetales Hidrogenadas</h4>
                            <p class="text-xs text-stone-500 mt-0.5">Utilizamos exclusivamente mantequilla pura de vaca y crema de leche fresca al 35%.</p>
                        </div>
                    </div>
                    <div class="p-4 rounded-2xl bg-cream border border-stone-200/80 flex items-start gap-3.5">
                        <div class="w-10 h-10 rounded-xl bg-amber-100 text-gold flex items-center justify-center shrink-0">
                            <i data-lucide="thermometer-snowflake" class="w-5 h-5"></i>
                        </div>
                        <div>
                            <h4 class="font-bold text-xs text-cocoa">Cadena de Frío Garantizada</h4>
                            <p class="text-xs text-stone-500 mt-0.5">Nuestras unidades de reparto mantienen temperatura controlada entre 2 °C y 4 °C.</p>
                        </div>
                    </div>
                </div>
            </div>

            <div class="lg:col-span-7 space-y-3">
                <h3 class="font-serif text-2xl font-bold text-cocoa mb-4">Preguntas Frecuentes y Conservación</h3>
                
                <details class="group bg-cream rounded-2xl border border-stone-200/80 p-5" open>
                    <summary class="flex justify-between items-center font-bold text-xs sm:text-sm text-cocoa cursor-pointer list-none">
                        <span>¿Con cuánta anticipación debo realizar mi pedido?</span>
                        <i data-lucide="chevron-down" class="w-4 h-4 text-berry group-open:rotate-180 transition-transform"></i>
                    </summary>
                    <p class="text-xs text-stone-600 mt-3 leading-relaxed">
                        Contamos con producción diaria disponible para entrega el mismo día si ordenas antes de las 13:00 hrs. Para pasteles de tamaño evento (+50%) o dedicatorias especiales sugerimos 24 horas de anticipación.
                    </p>
                </details>

                <details class="group bg-cream rounded-2xl border border-stone-200/80 p-5">
                    <summary class="flex justify-between items-center font-bold text-xs sm:text-sm text-cocoa cursor-pointer list-none">
                        <span>¿Cómo debo conservar mi pastel al recibirlo?</span>
                        <i data-lucide="chevron-down" class="w-4 h-4 text-berry group-open:rotate-180 transition-transform"></i>
                    </summary>
                    <p class="text-xs text-stone-600 mt-3 leading-relaxed">
                        Mantén el postre en refrigeración entre 2 °C y 5 °C dentro de su caja protectora. Te recomendamos sacarlo 15 minutos antes de servir para apreciar al máximo las notas aromáticas del cacao y las cremas.
                    </p>
                </details>

                <details class="group bg-cream rounded-2xl border border-stone-200/80 p-5">
                    <summary class="flex justify-between items-center font-bold text-xs sm:text-sm text-cocoa cursor-pointer list-none">
                        <span>¿Tienen opciones libres de gluten o para regalo empresarial?</span>
                        <i data-lucide="chevron-down" class="w-4 h-4 text-berry group-open:rotate-180 transition-transform"></i>
                    </summary>
                    <p class="text-xs text-stone-600 mt-3 leading-relaxed">
                        Sí, nuestro <strong>Cheesecake Vasco San Sebastián</strong> y nuestros <strong>Macarons Parisienses</strong> se elaboran sin harina de trigo. Además facturamos todos los pedidos corporativos.
                    </p>
                </details>
            </div>
        </div>
    </section>

    <!-- ===================================================================== -->
    <!-- PIE DE PÁGINA CON HIPERVÍNCULOS EXTERNOS FUNCIONALES                  -->
    <!-- ===================================================================== -->
    <footer id="contacto" class="bg-cocoa text-cream pt-14 pb-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 md:grid-cols-4 gap-10 pb-10 border-b border-stone-800">
            <div class="space-y-4">
                <div class="flex items-center gap-2.5">
                    <div class="w-9 h-9 rounded-xl bg-berry text-white flex items-center justify-center">
                        <i data-lucide="cake-slice" class="w-5 h-5"></i>
                    </div>
                    <span class="font-serif text-2xl font-bold">Dulce Encanto</span>
                </div>
                <p class="text-xs text-stone-400 leading-relaxed">
                    Boutique de alta repostería artesanal. Elaboración diaria con ingredientes de origen certificado.
                </p>
            </div>

            <div>
                <h4 class="text-xs font-bold uppercase tracking-wider text-amber-300 mb-4">Navegación</h4>
                <ul class="space-y-2.5 text-xs text-stone-300">
                    <li><a href="#inicio" class="hover:text-white transition-colors">Inicio</a></li>
                    <li><a href="#catalogo" class="hover:text-white transition-colors">Catálogo de Postres</a></li>
                    <li><a href="#galeria" class="hover:text-white transition-colors">Galería del Atelier</a></li>
                    <li><button onclick="openModal('events-modal')" class="hover:text-white transition-colors">Cotizar Mesa de Postres</button></li>
                </ul>
            </div>

            <div>
                <h4 class="text-xs font-bold uppercase tracking-wider text-amber-300 mb-4">Boutique & Horarios</h4>
                <ul class="space-y-2.5 text-xs text-stone-300">
                    <li>Av. Emilio Castelar 145, Polanco, CDMX</li>
                    <li>Lunes a Domingo: 09:00 – 21:00 hrs</li>
                    <li>
                        <a href="https://maps.google.com/?q=Polanco+CDMX" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-amber-300 hover:underline mt-1">
                            <i data-lucide="map-pin" class="w-3.5 h-3.5"></i> Abrir en Google Maps
                        </a>
                    </li>
                </ul>
            </div>

            <div>
                <h4 class="text-xs font-bold uppercase tracking-wider text-amber-300 mb-4">Conecta con Nosotros</h4>
                <div class="flex flex-col space-y-2.5 text-xs">
                    <a href="https://www.instagram.com/" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 text-stone-300 hover:text-white">
                        <i data-lucide="instagram" class="w-4 h-4 text-berry"></i> Instagram @dulceencanto.mx
                    </a>
                    <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 text-stone-300 hover:text-white">
                        <i data-lucide="facebook" class="w-4 h-4 text-berry"></i> Facebook Dulce Encanto
                    </a>
                    <a href="https://wa.me/525512345678?text=Hola%20Dulce%20Encanto,%20me%20gustaría%20información%20sobre%20un%20postre" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 text-emerald-400 hover:text-emerald-300 font-semibold">
                        <i data-lucide="message-circle" class="w-4 h-4"></i> Pedidos por WhatsApp
                    </a>
                </div>
            </div>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-6 flex flex-col sm:flex-row justify-between items-center text-[11px] text-stone-500 gap-2">
            <p>© 2026 Dulce Encanto Haute Pâtisserie. Todos los derechos reservados.</p>
            <p>Precios expresados en Pesos Mexicanos (MXN) con IVA incluido.</p>
        </div>
    </footer>

    <!-- ===================================================================== -->
    <!-- LÓGICA JAVASCRIPT COMPLETA                                            -->
    <!-- ===================================================================== -->
    <script>
        const desserts = [
            {
                id: 1,
                name: "Pastel Selva Negra Imperial",
                category: "pasteles",
                badge: "Más Vendido",
                price: 580,
                portions: "10 - 12 porciones",
                weight: "1.45 kg",
                calories: "340 kcal / porción",
                nutrition: { protein: "6.2 g", carbs: "38 g", fat: "18 g", sugar: "24 g" },
                pairing: "Espresso doble, Vino Oporto Tawny o Té Negro Earl Grey.",
                tastingNotes: "Notas intensas de cacao tostado al 70%, acidez equilibrada de cereza negra macerada y frescura láctea sedosa.",
                image: "https://images.unsplash.com/photo-1606890737304-57a1ca8a5b62?auto=format&fit=crop&w=900&q=85",
                gallery: [
                    { url: "https://images.unsplash.com/photo-1606890737304-57a1ca8a5b62?auto=format&fit=crop&w=1000&q=85", caption: "1/5 • Vista principal con virutas de cacao belga 70% talladas a mano" },
                    { url: "https://images.unsplash.com/photo-1578985545062-69928b1d9587?auto=format&fit=crop&w=1000&q=85", caption: "2/5 • Acabado brillante de ganache y decoración artesanal" },
                    { url: "https://images.unsplash.com/photo-1586985289688-ca3cf47d3e6e?auto=format&fit=crop&w=1000&q=85", caption: "3/5 • Corte interior: tres capas húmedas y crema chantilly natural" },
                    { url: "https://images.unsplash.com/photo-1511381939415-e44015466834?auto=format&fit=crop&w=1000&q=85", caption: "4/5 • Cacao belga de origen certificado utilizado en la receta" },
                    { url: "https://images.unsplash.com/photo-1550617931-e17a7b70dce2?auto=format&fit=crop&w=1000&q=85", caption: "5/5 • Presentación de empaque rígido con listón satinado" }
                ],
                reviews: [
                    { author: "Mariana V.", rating: 5, comment: "El mejor pastel de chocolate que he probado. Nada empalagoso y las cerezas son naturales." },
                    { author: "Roberto G.", rating: 5, comment: "Llegó súper frío y la placa con dedicatoria quedó perfecta." }
                ],
                shortDesc: "Bizcocho húmedo de cacao belga al 70%, crema chantilly natural y cerezas negras maceradas.",
                fullDesc: "Tres capas de bizcocho esponjoso elaborado con cacao alcalino belga, humedecido con reducción artesanal de cereza negra, relleno de crema batida fresca sin grasas vegetales y coronado con virutas de chocolate amargo.",
                ingredients: "Cacao belga 70%, harina de trigo refinada, huevo orgánico, crema de leche fresca (35% grasa), cerezas negras naturales, azúcar mascabado, vainilla de Papantla.",
                allergens: "Contiene gluten, huevo y lácteos."
            },
            {
                id: 2,
                name: "Tarta de Frutos Rojos y Mascarpone",
                category: "tartas",
                badge: "Temporada",
                price: 490,
                portions: "8 - 10 porciones",
                weight: "1.15 kg",
                calories: "295 kcal / porción",
                nutrition: { protein: "5.4 g", carbs: "32 g", fat: "16 g", sugar: "19 g" },
                pairing: "Prosecco frío, Té Blanco con pétalos de rosa o Americano suave.",
                tastingNotes: "Crujiente de mantequilla avellanada, cremosidad ligera de mascarpone y explosión fresca de frutos del bosque.",
                image: "https://images.unsplash.com/photo-1519915028121-7d3463d20b13?auto=format&fit=crop&w=900&q=85",
                gallery: [
                    { url: "https://images.unsplash.com/photo-1519915028121-7d3463d20b13?auto=format&fit=crop&w=1000&q=85", caption: "1/5 • Decoración abundante con fresas, frambuesas y zarzamoras frescas" },
                    { url: "https://images.unsplash.com/photo-1488477181946-6428a0291777?auto=format&fit=crop&w=1000&q=85", caption: "2/5 • Textura sedosa de crema mascarpone italiano y vainilla" },
                    { url: "https://images.unsplash.com/photo-1464305795204-6f5bbfc7fb81?auto=format&fit=crop&w=1000&q=85", caption: "3/5 • Fruta fresca seleccionada a mano cada mañana" },
                    { url: "https://images.unsplash.com/photo-1565958011703-44f9829ba187?auto=format&fit=crop&w=1000&q=85", caption: "4/5 • Rebanada perfecta con base sablée horneada al punto dorado" },
                    { url: "https://images.unsplash.com/photo-1550617931-e17a7b70dce2?auto=format&fit=crop&w=1000&q=85", caption: "5/5 • Caja térmica de lujo lista para obsequio" }
                ],
                reviews: [
                    { author: "Sofía L.", rating: 5, comment: "La fruta estaba súper fresca y la galleta de la base súper crujiente." }
                ],
                shortDesc: "Base crujiente sablée de mantequilla francesa con crema de mascarpone y bayas frescas.",
                fullDesc: "Base horneada al punto dorado con mantequilla pura, rellena de crema sedosa de queso mascarpone italiano y vainilla natural, decorada a mano con fresas, frambuesas, zarzamoras y arándanos.",
                ingredients: "Queso mascarpone, mantequilla sin sal AOP, harina de trigo, fresas, frambuesas, arándanos, azúcar glass, extracto natural de vainilla.",
                allergens: "Contiene gluten y lácteos."
            },
            {
                id: 3,
                name: "Cheesecake Vasco San Sebastián",
                category: "pasteles",
                badge: "Sin Gluten",
                price: 520,
                portions: "10 porciones",
                weight: "1.25 kg",
                calories: "360 kcal / porción",
                nutrition: { protein: "7.8 g", carbs: "26 g", fat: "25 g", sugar: "21 g" },
                pairing: "Café Cortado, Vino Dulce Pedro Ximénez o Infusión de Manzanilla.",
                tastingNotes: "Exterior caramelizado con notas tostadas y corazón fundente ultra cremoso con toque de flor de sal.",
                image: "https://images.unsplash.com/photo-1533134242443-d4fd215305ad?auto=format&fit=crop&w=900&q=85",
                gallery: [
                    { url: "https://images.unsplash.com/photo-1533134242443-d4fd215305ad?auto=format&fit=crop&w=1000&q=85", caption: "1/5 • Corteza caramelizada horneada a 230 °C" },
                    { url: "https://images.unsplash.com/photo-1524351199678-941a58a3df50?auto=format&fit=crop&w=1000&q=85", caption: "2/5 • Centro fundente ultra cremoso 100% libre de gluten" },
                    { url: "https://images.unsplash.com/photo-1488477181946-6428a0291777?auto=format&fit=crop&w=1000&q=85", caption: "3/5 • Ideal para acompañar con coulis de frutos rojos" },
                    { url: "https://images.unsplash.com/photo-1550617931-e17a7b70dce2?auto=format&fit=crop&w=1000&q=85", caption: "4/5 • Empaque protector con papel encerado artesanal" }
                ],
                reviews: [
                    { author: "Carlos M.", rating: 5, comment: "Al ser sin gluten es perfecto para mi familia y la textura es idéntica a los de España." }
                ],
                shortDesc: "Interior ultra cremoso con corteza caramelizada horneada a alta temperatura.",
                fullDesc: "Inspirado en la tradición del País Vasco. Horneado sin base de galleta para lograr una textura fundente en el centro y una superficie tostada con notas de caramelo.",
                ingredients: "Queso crema artesanal, crema ácida fresca, huevo orgánico, azúcar refinada, flor de sal.",
                allergens: "Libre de gluten. Contiene huevo y lácteos."
            },
            {
                id: 4,
                name: "Coffret de 6 Macarons Parisienses",
                category: "individuales",
                badge: "Regalo Ideal",
                price: 280,
                portions: "6 piezas gourmet",
                weight: "290 g",
                calories: "115 kcal / pieza",
                nutrition: { protein: "2.4 g", carbs: "15 g", fat: "5.2 g", sugar: "12 g" },
                pairing: "Champagne Brut, Té Matcha Ceremonial o Cappuccino.",
                tastingNotes: "Pistache iraní tostado, frambuesa rosa, chocolate 70%, limón amarillo, vainilla y caramelo salado.",
                image: "https://images.unsplash.com/photo-1569864358642-9d1684040f43?auto=format&fit=crop&w=900&q=85",
                gallery: [
                    { url: "https://images.unsplash.com/photo-1569864358642-9d1684040f43?auto=format&fit=crop&w=1000&q=85", caption: "1/5 • Surtido de 6 sabores de alta repostería francesa" },
                    { url: "https://images.unsplash.com/photo-1558326567-98ae2405596b?auto=format&fit=crop&w=1000&q=85", caption: "2/5 • Collarín perfecto y concha crujiente de almendra" },
                    { url: "https://images.unsplash.com/photo-1550617931-e17a7b70dce2?auto=format&fit=crop&w=1000&q=85", caption: "3/5 • Estuche rígido de lujo listo para regalo" }
                ],
                reviews: [
                    { author: "Andrea P.", rating: 5, comment: "El de pistache y el de frambuesa son una joya. Súper elegantes para regalar." }
                ],
                shortDesc: "Pistache iraní tostado, frambuesa rosa, chocolate 70%, limón amarillo y caramelo salado.",
                fullDesc: "Elaborados con harina de almendra marcona finamente tamizada y merengue francés. Crujientes por fuera y tiernos por dentro, rellenos de ganaches y compotas naturales.",
                ingredients: "Harina de almendra, clara de huevo, azúcar glass, pistache tostado, chocolate amargo, pulpa de frambuesa, mantequilla.",
                allergens: "Contiene frutos secos (almendra, pistache), huevo y lácteos."
            },
            {
                id: 5,
                name: "Tarta Cítrica de Limón y Merengue Suizo",
                category: "tartas",
                badge: "Clásico",
                price: 450,
                portions: "8 porciones",
                weight: "1.05 kg",
                calories: "310 kcal / porción",
                nutrition: { protein: "4.8 g", carbs: "41 g", fat: "14 g", sugar: "26 g" },
                pairing: "Té Verde Sencha frío, Limoncello o Espresso.",
                tastingNotes: "Acidez vibrante de limón amarillo Eureka equilibrada con la nube dulce de merengue flameado.",
                image: "https://images.unsplash.com/photo-1519869325930-281384150729?auto=format&fit=crop&w=900&q=85",
                gallery: [
                    { url: "https://images.unsplash.com/photo-1519869325930-281384150729?auto=format&fit=crop&w=1000&q=85", caption: "1/5 • Picos de merengue suizo dorados al soplete" },
                    { url: "https://images.unsplash.com/photo-1565958011703-44f9829ba187?auto=format&fit=crop&w=1000&q=85", caption: "2/5 • Interior sedoso de lemon curd natural" },
                    { url: "https://images.unsplash.com/photo-1550617931-e17a7b70dce2?auto=format&fit=crop&w=1000&q=85", caption: "3/5 • Empaque refrigerado de máxima protección" }
                ],
                reviews: [
                    { author: "Luis H.", rating: 5, comment: "El merengue tiene una textura increíble y el limón es 100% natural." }
                ],
                shortDesc: "Crema sedosa de limón amarillo Eureka coronada con merengue suizo flameado.",
                fullDesc: "Equilibrio vibrante entre acidez y dulzor: lemon curd cocinado a baño maría con ralladura natural sobre masa sablée crujiente y merengue aireado.",
                ingredients: "Limón amarillo, yema y clara de huevo, mantequilla pura, harina de trigo, azúcar.",
                allergens: "Contiene gluten, huevo y lácteos."
            },
            {
                id: 6,
                name: "Dúo de Tiramisú al Espresso Italiano",
                category: "individuales",
                badge: "Edición Café",
                price: 250,
                portions: "2 copas de cristal",
                weight: "460 g",
                calories: "330 kcal / copa",
                nutrition: { protein: "6.5 g", carbs: "34 g", fat: "19 g", sugar: "20 g" },
                pairing: "Amaretto, Ristretto italiano o Agua mineral con gas.",
                tastingNotes: "Aroma intenso a café recién molido, cremosidad de mascarpone y amargor fino de cacao alcalino.",
                image: "https://images.unsplash.com/photo-1571877227200-a0d98ea607e9?auto=format&fit=crop&w=900&q=85",
                gallery: [
                    { url: "https://images.unsplash.com/photo-1571877227200-a0d98ea607e9?auto=format&fit=crop&w=1000&q=85", caption: "1/5 • Capas de mascarpone y cacao puro alcalino" },
                    { url: "https://images.unsplash.com/photo-1542124948-dc391252a940?auto=format&fit=crop&w=1000&q=85", caption: "2/5 • Infusión con espresso 100% arábica recién extraído" }
                ],
                reviews: [
                    { author: "Elena R.", rating: 5, comment: "El sabor a café espresso auténtico es espectacular." }
                ],
                shortDesc: "Bizcochos savoiardi bañados en café espresso de altura y crema aireada de mascarpone.",
                fullDesc: "Receta clásica italiana con café espresso recién extraído, crema de mascarpone pasteurizada y cobertura generosa de cacao puro alcalino sin azúcar.",
                ingredients: "Queso mascarpone, café espresso 100% arábica, bizcocho savoiardi, yema de huevo, cacao puro.",
                allergens: "Contiene gluten, huevo y lácteos."
            },
            {
                id: 7,
                name: "Pastel Mil Hojas de Vainilla y Caramelo",
                category: "pasteles",
                badge: "Alta Técnica",
                price: 540,
                portions: "8 - 10 porciones",
                weight: "1.20 kg",
                calories: "375 kcal / porción",
                nutrition: { protein: "5.9 g", carbs: "44 g", fat: "20 g", sugar: "25 g" },
                pairing: "Latte de vainilla, Sidra artesanal o Té Rooibos.",
                tastingNotes: "Láminas extra crujientes caramelizadas con crema diplomática de vainilla de Papantla.",
                image: "https://images.unsplash.com/photo-1587314168485-3236d6710814?auto=format&fit=crop&w=900&q=85",
                gallery: [
                    { url: "https://images.unsplash.com/photo-1587314168485-3236d6710814?auto=format&fit=crop&w=1000&q=85", caption: "1/5 • Hojaldre invertido caramelizado con crema diplomática" },
                    { url: "https://images.unsplash.com/photo-1551024601-bec78aea704b?auto=format&fit=crop&w=1000&q=85", caption: "2/5 • Vainilla natural de Papantla con semillas visibles" },
                    { url: "https://images.unsplash.com/photo-1509440159596-0249088772ff?auto=format&fit=crop&w=1000&q=85", caption: "3/5 • Hojaldre laminado de 729 capas horneado al día" }
                ],
                reviews: [
                    { author: "Jorge T.", rating: 5, comment: "Súper crujiente a pesar de tener crema, se nota que lo arman al momento." }
                ],
                shortDesc: "Láminas crujientes de hojaldre caramelizado intercaladas con crema diplomática de vainilla.",
                fullDesc: "Hojaldre artesanal de 729 capas horneado entre placas para lograr una textura crujiente dorada, relleno al momento con crema pastelera ligera infusionada con vaina de vainilla.",
                ingredients: "Mantequilla francesa, harina de trigo, leche entera, yema de huevo, vaina de vainilla natural, azúcar caramelizada.",
                allergens: "Contiene gluten, huevo y lácteos."
            },
            {
                id: 8,
                name: "Éclairs Gourmet de Avellana y Praliné",
                category: "individuales",
                badge: "Nuevo",
                price: 265,
                portions: "Caja con 4 piezas",
                weight: "380 g",
                calories: "240 kcal / pieza",
                nutrition: { protein: "4.6 g", carbs: "25 g", fat: "13 g", sugar: "16 g" },
                pairing: "Cappuccino italiano, Chocolate caliente o Café filtrado.",
                tastingNotes: "Pasta choux ligera, praliné cremoso de avellana tostada del Piamonte y glaseado gianduja.",
                image: "https://images.unsplash.com/photo-1612203985729-70726954388c?auto=format&fit=crop&w=900&q=85",
                gallery: [
                    { url: "https://images.unsplash.com/photo-1612203985729-70726954388c?auto=format&fit=crop&w=1000&q=85", caption: "1/5 • Pasta choux glaseada con praliné de avellana" },
                    { url: "https://images.unsplash.com/photo-1550617931-e17a7b70dce2?auto=format&fit=crop&w=1000&q=85", caption: "2/5 • Relleno cremoso con avellanas tostadas del Piamonte" }
                ],
                reviews: [
                    { author: "Paola D.", rating: 5, comment: "El relleno de praliné de avellana es adictivo." }
                ],
                shortDesc: "Pasta choux ligera rellena de muselina de avellana tostada y glaseado brillante de gianduja.",
                fullDesc: "Clásico de la pastelería francesa elaborado con pasta choux horneada al momento, rellena de crema de praliné artesanal y decorada con avellanas caramelizadas.",
                ingredients: "Avellana tostada, chocolate con leche belga, mantequilla, harina de trigo, huevo, leche entera.",
                allergens: "Contiene frutos secos (avellana), gluten, huevo y lácteos."
            }
        ];

        const atelierPhotos = [
            {
                title: "Templado de Chocolate Belga",
                tag: "Chocolatería",
                url: "https://images.unsplash.com/photo-1511381939415-e44015466834?auto=format&fit=crop&w=900&q=85",
                story: "Trabajamos el chocolate sobre mesas de mármol frío controlando curvas exactas de temperatura (45 °C a 27 °C y 31 °C) para garantizar un brillo espejo y un chasquido perfecto en cada placa."
            },
            {
                title: "Selección de Fruta de Temporada",
                tag: "Origen Natural",
                url: "https://images.unsplash.com/photo-1464305795204-6f5bbfc7fb81?auto=format&fit=crop&w=900&q=85",
                story: "Cada mañana recibimos fresas, frambuesas y zarzamoras de cultivos locales seleccionados. Lavamos y desinfectamos pieza por pieza antes de colocarlas sobre nuestras tartas."
            },
            {
                title: "Horneado de Hojaldre Artesanal",
                tag: "Panadería Fina",
                url: "https://images.unsplash.com/photo-1509440159596-0249088772ff?auto=format&fit=crop&w=900&q=85",
                story: "Nuestras masas laminadas reposan 24 horas en frío para desarrollar aromas complejos de mantequilla avellanada y capas crujientes que se deshacen al paladar."
            },
            {
                title: "Montaje para Eventos y Bodas",
                tag: "Celebraciones",
                url: "https://images.unsplash.com/photo-1535254973040-607b474cb50d?auto=format&fit=crop&w=900&q=85",
                story: "Diseñamos pasteles estructurales de múltiples niveles y mesas de postres personalizadas con flores orgánicas comestibles y acabados en hoja de oro de 24 quilates."
            },
            {
                title: "Petits Gâteaux y Macarons",
                tag: "Alta Precisión",
                url: "https://images.unsplash.com/photo-1558326567-98ae2405596b?auto=format&fit=crop&w=900&q=85",
                story: "Nuestros macarons descansan 48 horas en maduración controlada antes de salir a vitrina para alcanzar el equilibrio ideal entre corteza crujiente y relleno cremoso."
            },
            {
                title: "Empaque Boutique de Regalo",
                tag: "Experiencia VIP",
                url: "https://images.unsplash.com/photo-1550617931-e17a7b70dce2?auto=format&fit=crop&w=900&q=85",
                story: "Cada caja rígida se sella con listón satinado y tarjeta impresa personalizada para que abrir tu postre sea una experiencia memorable."
            }
        ];

        let cart = [];
        let wishlist = [];
        let currentCategory = 'all';
        let discountApplied = false;
        let selectedPayment = 'card';
        let authMode = 'login';
        let currentUser = null;
        let userOrders = [];

        window.addEventListener('DOMContentLoaded', () => {
            applyFilters();
            renderAtelierGallery();
            updateCartUI();
            lucide.createIcons();
        });

        function setCategoryFilter(category, btn) {
            currentCategory = category;
            document.querySelectorAll('.cat-btn').forEach(b => {
                b.classList.remove('bg-cocoa', 'text-white');
                b.classList.add('bg-cream', 'text-stone-600');
            });
            btn.classList.remove('bg-cream', 'text-stone-600');
            btn.classList.add('bg-cocoa', 'text-white');
            applyFilters();
        }

        function applyFilters() {
            const query = document.getElementById('search-input').value.toLowerCase().trim();
            const sortBy = document.getElementById('sort-select').value;

            let filtered = desserts.filter(item => {
                const matchCat = currentCategory === 'all' || item.category === currentCategory;
                const matchQuery = !query ||
                    item.name.toLowerCase().includes(query) ||
                    item.shortDesc.toLowerCase().includes(query) ||
                    item.ingredients.toLowerCase().includes(query);
                return matchCat && matchQuery;
            });

            if (sortBy === 'price-asc') filtered.sort((a, b) => a.price - b.price);
            if (sortBy === 'price-desc') filtered.sort((a, b) => b.price - a.price);

            const grid = document.getElementById('products-grid');
            if (filtered.length === 0) {
                grid.innerHTML = `<div class="col-span-full text-center py-12 text-stone-500 text-sm">No encontramos postres con ese criterio de búsqueda.</div>`;
                return;
            }

            grid.innerHTML = filtered.map(item => {
                const isFav = wishlist.includes(item.id);
                return `
                    <div class="group bg-cream rounded-[1.75rem] overflow-hidden border border-stone-200/80 hover:border-berry/40 hover:shadow-xl transition-all duration-300 flex flex-col justify-between">
                        <div>
                            <div class="relative h-60 overflow-hidden bg-sand cursor-pointer" onclick="openProductDetail(${item.id})">
                                <img src="${item.image}" alt="${item.name}" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                                <span class="absolute top-3.5 left-3.5 px-3 py-1 rounded-full bg-cocoa/85 backdrop-blur-sm text-amber-200 text-[10px] font-bold uppercase tracking-wider">${item.badge}</span>
                                <span class="absolute bottom-3 left-3 px-2.5 py-1 rounded-lg bg-black/60 backdrop-blur-sm text-white text-[10px] font-semibold flex items-center gap-1">
                                    <i data-lucide="images" class="w-3 h-3"></i> ${item.gallery.length} fotos
                                </span>
                                <button type="button" onclick="event.stopPropagation(); toggleWishlist(${item.id})" class="absolute top-3.5 right-3.5 w-9 h-9 rounded-full bg-white/90 text-cocoa flex items-center justify-center shadow hover:scale-110 transition-transform" title="Guardar en Favoritos">
                                    <i data-lucide="heart" class="w-4 h-4 ${isFav ? 'text-berry fill-current' : ''}"></i>
                                </button>
                            </div>

                            <div class="p-5 space-y-2">
                                <div class="flex justify-between items-start gap-2">
                                    <h3 onclick="openProductDetail(${item.id})" class="font-serif text-xl font-bold text-cocoa leading-snug cursor-pointer hover:text-berry transition-colors">${item.name}</h3>
                                </div>
                                <p class="text-xs text-stone-500 line-clamp-2 leading-relaxed">${item.shortDesc}</p>
                                <div class="flex items-center gap-3 pt-1 text-[11px] text-stone-500 font-medium">
                                    <span>• ${item.portions}</span>
                                    <span>• ${item.weight}</span>
                                </div>
                            </div>
                        </div>

                        <div class="p-5 pt-0 space-y-2.5">
                            <div class="flex items-baseline justify-between border-t border-stone-200/70 pt-3">
                                <span class="text-lg font-bold text-berry">$${item.price} MXN</span>
                                <button onclick="openProductDetail(${item.id})" class="text-xs font-bold text-cocoa underline hover:text-berry">Ver Galería y Ficha</button>
                            </div>
                            <button onclick="addToCart(${item.id})" class="w-full py-2.5 rounded-xl bg-cocoa text-white text-xs font-bold hover:bg-berry transition-colors flex items-center justify-center gap-2">
                                <i data-lucide="plus" class="w-3.5 h-3.5"></i> Añadir Rápido
                            </button>
                        </div>
                    </div>
                `;
            }).join('');

            lucide.createIcons();
        }

        function renderAtelierGallery() {
            const grid = document.getElementById('atelier-gallery-grid');
            grid.innerHTML = atelierPhotos.map((photo, idx) => `
                <div onclick="openLightbox(${idx})" class="group relative h-72 rounded-3xl overflow-hidden cursor-pointer shadow-md border border-stone-200">
                    <img src="${photo.url}" alt="${photo.title}" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                    <div class="absolute inset-0 bg-gradient-to-t from-cocoa/85 via-cocoa/20 to-transparent p-5 flex flex-col justify-end">
                        <span class="text-[10px] font-bold uppercase tracking-widest text-amber-300">${photo.tag}</span>
                        <h4 class="font-serif text-xl font-bold text-white">${photo.title}</h4>
                        <p class="text-[11px] text-stone-200 mt-1 flex items-center gap-1">
                            <i data-lucide="zoom-in" class="w-3.5 h-3.5"></i> Clic para ampliar historia
                        </p>
                    </div>
                </div>
            `).join('');
            lucide.createIcons();
        }

        function openLightbox(idx) {
            const photo = atelierPhotos[idx];
            document.getElementById('lightbox-content').innerHTML = `
                <img src="${photo.url}" alt="${photo.title}" class="w-full h-80 sm:h-96 object-cover">
                <div class="p-6 sm:p-8 space-y-2">
                    <span class="text-xs font-bold uppercase tracking-widest text-berry">${photo.tag}</span>
                    <h3 class="font-serif text-3xl font-bold text-cocoa">${photo.title}</h3>
                    <p class="text-xs sm:text-sm text-stone-600 leading-relaxed">${photo.story}</p>
                </div>
            `;
            openModal('lightbox-modal');
        }

        function toggleWishlist(id) {
            const index = wishlist.indexOf(id);
            const product = desserts.find(d => d.id === id);
            if (index === -1) {
                wishlist.push(id);
                showToast(`"${product.name}" guardado en tus favoritos.`);
            } else {
                wishlist.splice(index, 1);
                showToast(`"${product.name}" eliminado de favoritos.`);
            }
            document.getElementById('wishlist-badge').textContent = wishlist.length;
            applyFilters();
        }

        function renderWishlistModal() {
            const container = document.getElementById('wishlist-items-container');
            if (wishlist.length === 0) {
                container.innerHTML = `<p class="text-xs text-stone-500 text-center py-8">Aún no has guardado postres en tu lista de deseos.</p>`;
                return;
            }
            container.innerHTML = wishlist.map(id => {
                const p = desserts.find(d => d.id === id);
                return `
                    <div class="flex items-center justify-between gap-3 p-3 rounded-2xl bg-cream border border-stone-200">
                        <div class="flex items-center gap-3 min-w-0">
                            <img src="${p.image}" class="w-12 h-12 rounded-xl object-cover shrink-0">
                            <div class="min-w-0">
                                <p class="font-bold text-xs text-cocoa truncate">${p.name}</p>
                                <p class="text-xs text-berry font-bold">$${p.price} MXN</p>
                            </div>
                        </div>
                        <button onclick="addToCart(${p.id}); closeModal('wishlist-modal')" class="px-3 py-1.5 rounded-xl bg-cocoa text-white text-[11px] font-bold hover:bg-berry shrink-0">Agregar</button>
                    </div>
                `;
            }).join('');
        }

        let activeDetailProduct = null;
        let currentGalleryIndex = 0;
        let selectedSizeMultiplier = 1;
        let selectedSizeLabel = 'Estándar';

        function openProductDetail(id) {
            const product = desserts.find(d => d.id === id);
            if (!product) return;

            activeDetailProduct = product;
            currentGalleryIndex = 0;
            selectedSizeMultiplier = 1;
            selectedSizeLabel = product.portions;

            const gallery = product.gallery || [{ url: product.image, caption: product.name }];
            const relatedProducts = desserts.filter(d => d.id !== id).slice(0, 2);

            const content = document.getElementById('detail-modal-content');
            content.innerHTML = `
                <div class="grid grid-cols-1 lg:grid-cols-12 max-h-[90vh] overflow-y-auto">
                    
                    <div class="lg:col-span-6 bg-sand/60 flex flex-col justify-between border-b lg:border-b-0 lg:border-r border-stone-200">
                        <div class="relative h-72 sm:h-96 lg:h-[430px] bg-cocoa overflow-hidden group">
                            <img id="detail-main-img" src="${gallery[0].url}" alt="${product.name}" class="w-full h-full object-cover transition-all duration-500">
                            
                            <button type="button" onclick="stepDetailGallery(-1)" class="absolute left-3 top-1/2 -translate-y-1/2 w-10 h-10 rounded-full bg-white/90 text-cocoa flex items-center justify-center shadow-lg hover:bg-white transition-all" title="Foto anterior">
                                <i data-lucide="chevron-left" class="w-5 h-5"></i>
                            </button>
                            <button type="button" onclick="stepDetailGallery(1)" class="absolute right-3 top-1/2 -translate-y-1/2 w-10 h-10 rounded-full bg-white/90 text-cocoa flex items-center justify-center shadow-lg hover:bg-white transition-all" title="Siguiente foto">
                                <i data-lucide="chevron-right" class="w-5 h-5"></i>
                            </button>

                            <span class="absolute top-4 left-4 px-3.5 py-1 rounded-full bg-cocoa/90 text-amber-200 text-xs font-bold tracking-wide shadow">${product.badge}</span>
                            <span id="detail-photo-counter" class="absolute top-4 right-4 px-3 py-1 rounded-full bg-black/60 backdrop-blur-md text-white text-xs font-semibold">1 / ${gallery.length}</span>

                            <div class="absolute bottom-0 inset-x-0 bg-gradient-to-t from-black/85 via-black/40 to-transparent p-4">
                                <p id="detail-img-caption" class="text-xs sm:text-sm text-white font-medium">${gallery[0].caption}</p>
                            </div>
                        </div>

                        <div class="p-4 space-y-3 bg-white">
                            <p class="text-[11px] font-bold uppercase tracking-wider text-stone-400">Explora las vistas del producto (${gallery.length} fotografías):</p>
                            <div class="flex gap-2.5 overflow-x-auto pb-1">
                                ${gallery.map((imgObj, i) => `
                                    <button type="button" onclick="setDetailGalleryIndex(${i})" class="detail-thumb-btn relative w-20 h-16 rounded-2xl overflow-hidden border-2 ${i === 0 ? 'border-berry ring-2 ring-berry/20' : 'border-stone-200 opacity-70 hover:opacity-100'} shrink-0 transition-all">
                                        <img src="${imgObj.url}" class="w-full h-full object-cover">
                                    </button>
                                `).join('')}
                            </div>

                            <div class="pt-3 border-t border-stone-100 hidden lg:block">
                                <p class="text-[11px] font-bold uppercase tracking-wider text-stone-400 mb-2">También te puede enamorar:</p>
                                <div class="grid grid-cols-2 gap-2.5">
                                    ${relatedProducts.map(rel => `
                                        <div onclick="openProductDetail(${rel.id})" class="flex items-center gap-2.5 p-2 rounded-xl border border-stone-200/80 hover:border-berry cursor-pointer bg-cream/60 transition-colors">
                                            <img src="${rel.image}" class="w-11 h-11 rounded-lg object-cover shrink-0">
                                            <div class="min-w-0">
                                                <p class="font-bold text-xs text-cocoa truncate">${rel.name}</p>
                                                <p class="text-[11px] text-berry font-bold">$${rel.price} MXN</p>
                                            </div>
                                        </div>
                                    `).join('')}
                                </div>
                            </div>
                        </div>
                    </div>

                    <div class="lg:col-span-6 p-6 sm:p-8 flex flex-col justify-between space-y-5 bg-white relative">
                        <button onclick="closeModal('detail-modal')" class="self-end w-9 h-9 rounded-full bg-sand text-cocoa flex items-center justify-center hover:bg-berry hover:text-white transition-colors">
                            <i data-lucide="x" class="w-5 h-5"></i>
                        </button>

                        <div class="space-y-4">
                            <div>
                                <div class="flex items-center gap-2 text-xs text-gold font-bold mb-1">
                                    <i data-lucide="award" class="w-4 h-4"></i>
                                    <span>Elaboración Artesanal Bajo Pedido</span>
                                </div>
                                <h3 class="font-serif text-3xl sm:text-4xl font-bold text-cocoa leading-tight">${product.name}</h3>
                                <div class="flex items-baseline gap-3 mt-2">
                                    <span id="detail-dynamic-price" class="text-3xl font-bold text-berry">$${product.price} MXN</span>
                                    <span class="text-xs text-stone-500">IVA incluido • Frescura garantizada</span>
                                </div>
                            </div>

                            <div class="border-b border-stone-200 flex gap-4 text-xs font-bold">
                                <button type="button" onclick="switchDetailTab('desc')" id="dtab-btn-desc" class="dtab-btn pb-2.5 border-b-2 border-berry text-berry">Descripción y Cata</button>
                                <button type="button" onclick="switchDetailTab('ing')" id="dtab-btn-ing" class="dtab-btn pb-2.5 border-b-2 border-transparent text-stone-500 hover:text-cocoa">Ingredientes y Nutrición</button>
                                <button type="button" onclick="switchDetailTab('rev')" id="dtab-btn-rev" class="dtab-btn pb-2.5 border-b-2 border-transparent text-stone-500 hover:text-cocoa">Reseñas (${product.reviews.length})</button>
                            </div>

                            <div id="dtab-panel-desc" class="dtab-panel space-y-3 text-xs sm:text-sm text-stone-600">
                                <p class="leading-relaxed">${product.fullDesc}</p>
                                <div class="p-3.5 rounded-2xl bg-cream border border-stone-200/80 space-y-1.5 text-xs">
                                    <p><strong class="text-cocoa">Notas de Cata:</strong> ${product.tastingNotes}</p>
                                    <p><strong class="text-cocoa">Maridaje Sugerido:</strong> ${product.pairing}</p>
                                </div>
                            </div>

                            <div id="dtab-panel-ing" class="dtab-panel hidden space-y-3 text-xs">
                                <div class="p-3.5 rounded-2xl bg-cream border border-stone-200/80 space-y-1.5">
                                    <p class="font-bold text-cocoa uppercase tracking-wider">Lista Explícita de Ingredientes:</p>
                                    <p class="text-stone-600 leading-relaxed">${product.ingredients}</p>
                                    <p class="text-berry font-bold pt-1">${product.allergens}</p>
                                </div>
                                <div class="grid grid-cols-4 gap-2 text-center">
                                    <div class="p-2.5 rounded-xl bg-sand/70">
                                        <p class="text-[10px] text-stone-500 uppercase">Energía</p>
                                        <p class="font-bold text-cocoa">${product.calories.split(' ')[0]} kcal</p>
                                    </div>
                                    <div class="p-2.5 rounded-xl bg-sand/70">
                                        <p class="text-[10px] text-stone-500 uppercase">Proteína</p>
                                        <p class="font-bold text-cocoa">${product.nutrition.protein}</p>
                                    </div>
                                    <div class="p-2.5 rounded-xl bg-sand/70">
                                        <p class="text-[10px] text-stone-500 uppercase">Grasas</p>
                                        <p class="font-bold text-cocoa">${product.nutrition.fat}</p>
                                    </div>
                                    <div class="p-2.5 rounded-xl bg-sand/70">
                                        <p class="text-[10px] text-stone-500 uppercase">Carbohidratos</p>
                                        <p class="font-bold text-cocoa">${product.nutrition.carbs}</p>
                                    </div>
                                </div>
                            </div>

                            <div id="dtab-panel-rev" class="dtab-panel hidden space-y-2.5 text-xs max-h-40 overflow-y-auto">
                                ${product.reviews.map(r => `
                                    <div class="p-3 rounded-2xl bg-cream border border-stone-200/80">
                                        <div class="flex justify-between items-center mb-1">
                                            <span class="font-bold text-cocoa">${r.author}</span>
                                            <span class="text-goldLight font-bold">★★★★★</span>
                                        </div>
                                        <p class="text-stone-600 italic">"${r.comment}"</p>
                                    </div>
                                `).join('')}
                            </div>

                            <div class="space-y-2 pt-1">
                                <label class="block text-[11px] font-bold uppercase tracking-wider text-stone-500">1. Elige Presentación / Tamaño:</label>
                                <div class="grid grid-cols-2 gap-2.5">
                                    <button type="button" onclick="selectDetailSize(1, '${product.portions}', this)" class="size-opt-btn p-2.5 rounded-xl border-2 border-berry bg-rosePastel/25 text-left transition-all">
                                        <p class="font-bold text-xs text-cocoa">Estándar (${product.portions})</p>
                                        <p class="text-[11px] text-berry font-semibold">$${product.price} MXN</p>
                                    </button>
                                    <button type="button" onclick="selectDetailSize(1.45, 'Familiar / Evento (+50%)', this)" class="size-opt-btn p-2.5 rounded-xl border border-stone-200 text-left hover:border-berry transition-all">
                                        <p class="font-bold text-xs text-cocoa">Tamaño Evento (+50%)</p>
                                        <p class="text-[11px] text-stone-600 font-semibold">$${Math.round(product.price * 1.45)} MXN</p>
                                    </button>
                                </div>
                            </div>

                            <div class="p-3.5 rounded-2xl bg-sand/60 border border-amber-200/70 space-y-2.5">
                                <label class="flex items-center gap-1.5 text-xs font-bold text-cocoa">
                                    <i data-lucide="pen-tool" class="w-3.5 h-3.5 text-berry"></i>
                                    <span>2. Dedicatoria en Placa de Chocolate (Sin costo):</span>
                                </label>
                                <input type="text" id="custom-dedication-input" maxlength="45" placeholder="Ej. ¡Feliz Cumpleaños! (Máx. 45 caracteres)" class="w-full px-3.5 py-2 rounded-xl bg-white border border-stone-200 text-xs focus:outline-none focus:border-berry">
                                
                                <label class="flex items-center gap-2 text-xs text-cocoa pt-1 cursor-pointer">
                                    <input type="checkbox" id="extra-sparkler-checkbox" onchange="updateDetailDynamicPrice()" class="rounded text-berry focus:ring-berry">
                                    <span>Agregar Vela de Bengala Dorada + Tarjeta Impresa (+$35 MXN)</span>
                                </label>
                            </div>
                        </div>

                        <button onclick="addCustomToCart(${product.id})" class="w-full py-4 rounded-2xl bg-berry text-white font-bold text-sm hover:bg-berryDark transition-all flex items-center justify-center gap-2 shadow-xl shadow-berry/20">
                            <i data-lucide="shopping-bag" class="w-4 h-4"></i>
                            <span id="detail-add-btn-label">Agregar a mi Bolsa — $${product.price} MXN</span>
                        </button>
                    </div>
                </div>
            `;
            openModal('detail-modal');
            lucide.createIcons();
        }

        function setDetailGalleryIndex(index) {
            if (!activeDetailProduct) return;
            const gallery = activeDetailProduct.gallery;
            currentGalleryIndex = (index + gallery.length) % gallery.length;
            const item = gallery[currentGalleryIndex];

            document.getElementById('detail-main-img').src = item.url;
            document.getElementById('detail-img-caption').textContent = item.caption;
            document.getElementById('detail-photo-counter').textContent = `${currentGalleryIndex + 1} / ${gallery.length}`;

            document.querySelectorAll('.detail-thumb-btn').forEach((btn, idx) => {
                if (idx === currentGalleryIndex) {
                    btn.classList.remove('border-stone-200', 'opacity-70');
                    btn.classList.add('border-berry', 'ring-2', 'ring-berry/20');
                } else {
                    btn.classList.remove('border-berry', 'ring-2', 'ring-berry/20');
                    btn.classList.add('border-stone-200', 'opacity-70');
                }
            });
        }

        function stepDetailGallery(step) {
            setDetailGalleryIndex(currentGalleryIndex + step);
        }

        function switchDetailTab(tabName) {
            document.querySelectorAll('.dtab-btn').forEach(btn => {
                btn.classList.remove('border-berry', 'text-berry');
                btn.classList.add('border-transparent', 'text-stone-500');
            });
            const activeBtn = document.getElementById(`dtab-btn-${tabName}`);
            activeBtn.classList.remove('border-transparent', 'text-stone-500');
            activeBtn.classList.add('border-berry', 'text-berry');

            document.querySelectorAll('.dtab-panel').forEach(panel => panel.classList.add('hidden'));
            document.getElementById(`dtab-panel-${tabName}`).classList.remove('hidden');
        }

        function selectDetailSize(multiplier, label, btn) {
            selectedSizeMultiplier = multiplier;
            selectedSizeLabel = label;
            document.querySelectorAll('.size-opt-btn').forEach(b => {
                b.classList.remove('border-2', 'border-berry', 'bg-rosePastel/25');
                b.classList.add('border', 'border-stone-200');
            });
            btn.classList.remove('border', 'border-stone-200');
            btn.classList.add('border-2', 'border-berry', 'bg-rosePastel/25');
            updateDetailDynamicPrice();
        }

        function updateDetailDynamicPrice() {
            if (!activeDetailProduct) return;
            const hasExtra = document.getElementById('extra-sparkler-checkbox')?.checked ? 35 : 0;
            const finalPrice = Math.round(activeDetailProduct.price * selectedSizeMultiplier) + hasExtra;
            document.getElementById('detail-dynamic-price').textContent = `$${finalPrice} MXN`;
            document.getElementById('detail-add-btn-label').textContent = `Agregar a mi Bolsa — $${finalPrice} MXN`;
        }

        function addCustomToCart(productId) {
            const product = desserts.find(p => p.id === productId);
            const dedication = document.getElementById('custom-dedication-input').value.trim();
            const hasExtra = document.getElementById('extra-sparkler-checkbox').checked;
            const unitPrice = Math.round(product.price * selectedSizeMultiplier) + (hasExtra ? 35 : 0);

            const customSummary = [
                selectedSizeMultiplier > 1 ? 'Tamaño Evento' : '',
                hasExtra ? '+Vela y Tarjeta' : '',
                dedication ? `"${dedication}"` : ''
            ].filter(Boolean).join(' • ');

            const existing = cart.find(item => item.id === productId && item.dedication === customSummary && item.price === unitPrice);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...product, price: unitPrice, qty: 1, dedication: customSummary });
            }

            updateCartUI();
            showToast(`"${product.name}" personalizado añadido a tu bolsa.`);
            closeModal('detail-modal');
        }

        function addToCart(productId, dedication = '') {
            const product = desserts.find(p => p.id === productId);
            const existing = cart.find(item => item.id === productId && item.dedication === dedication);

            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...product, qty: 1, dedication });
            }

            updateCartUI();
            showToast(`"${product.name}" añadido a tu bolsa.`);
        }

        function updateQuantity(index, delta) {
            cart[index].qty += delta;
            if (cart[index].qty <= 0) {
                cart.splice(index, 1);
            }
            updateCartUI();
        }

        function applyCoupon() {
            const code = document.getElementById('coupon-input').value.trim().toUpperCase();
            if (code === 'DULCE15') {
                discountApplied = true;
                updateCartUI();
                showToast('¡Cupón DULCE15 aplicado! 15% de descuento en tu subtotal.');
            } else {
                showToast('Código no válido. Prueba con DULCE15.');
            }
        }

        function copyPromoCode(code) {
            const temp = document.createElement('input');
            temp.value = code;
            document.body.appendChild(temp);
            temp.select();
            document.execCommand('copy');
            document.body.removeChild(temp);
            showToast(`Código "${code}" copiado al portapapeles.`);
        }

        function updateCartUI() {
            const badge = document.getElementById('cart-badge');
            const container = document.getElementById('cart-items-container');
            const subtotalEl = document.getElementById('cart-subtotal');
            const discountRow = document.getElementById('discount-row');
            const discountEl = document.getElementById('cart-discount');
            const shippingEl = document.getElementById('cart-shipping');
            const totalEl = document.getElementById('cart-total');
            const checkoutBtn = document.getElementById('btn-proceed-checkout');

            const totalItems = cart.reduce((sum, item) => sum + item.qty, 0);
            badge.textContent = totalItems;

            const subtotal = cart.reduce((sum, item) => sum + (item.price * item.qty), 0);
            const goal = 650;
            const progress = Math.min((subtotal / goal) * 100, 100);
            document.getElementById('free-shipping-bar').style.width = `${progress}%`;

            if (subtotal >= goal) {
                document.getElementById('free-shipping-text').innerHTML = `<span class="text-emerald-700 font-bold">¡Felicidades! Tienes envío refrigerado GRATIS.</span>`;
            } else {
                const remaining = goal - subtotal;
                document.getElementById('free-shipping-text').textContent = `Agrega $${remaining.toFixed(0)} MXN más para envío refrigerado GRATIS`;
            }

            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="h-full flex flex-col items-center justify-center text-center py-12 space-y-3">
                        <div class="w-16 h-16 rounded-full bg-sand text-berry flex items-center justify-center">
                            <i data-lucide="shopping-bag" class="w-7 h-7"></i>
                        </div>
                        <p class="font-serif text-2xl font-bold text-cocoa">Tu bolsa está vacía</p>
                        <p class="text-xs text-stone-500 max-w-xs">Explora nuestra colección de alta repostería y personaliza tu pedido.</p>
                    </div>
                `;
                subtotalEl.textContent = '$0.00 MXN';
                discountRow.classList.add('hidden');
                shippingEl.textContent = '$0.00 MXN';
                totalEl.textContent = '$0.00 MXN';
                checkoutBtn.disabled = true;
                checkoutBtn.classList.add('opacity-50', 'cursor-not-allowed');
                lucide.createIcons();
                return;
            }

            checkoutBtn.disabled = false;
            checkoutBtn.classList.remove('opacity-50', 'cursor-not-allowed');

            const discountAmount = discountApplied ? subtotal * 0.15 : 0;
            const shipping = subtotal >= goal ? 0 : 85;
            const total = subtotal - discountAmount + shipping;

            if (discountApplied) {
                discountRow.classList.remove('hidden');
                discountEl.textContent = `-$${discountAmount.toFixed(2)} MXN`;
            } else {
                discountRow.classList.add('hidden');
            }

            container.innerHTML = cart.map((item, idx) => `
                <div class="flex items-center gap-3.5 p-3.5 rounded-2xl border border-stone-200/80 bg-cream/60">
                    <img src="${item.image}" alt="${item.name}" class="w-16 h-16 rounded-xl object-cover shrink-0">
                    <div class="flex-1 min-w-0">
                        <h4 class="font-bold text-xs text-cocoa truncate">${item.name}</h4>
                        ${item.dedication ? `<p class="text-[11px] text-gold italic truncate mt-0.5">${item.dedication}</p>` : ''}
                        <p class="text-xs text-berry font-bold mt-1">$${(item.price * item.qty).toFixed(2)} MXN</p>
                    </div>
                    <div class="flex items-center gap-2 bg-white border border-stone-200 rounded-xl p-1">
                        <button onclick="updateQuantity(${idx}, -1)" class="w-6 h-6 flex items-center justify-center text-stone-600 hover:text-berry font-bold">-</button>
                        <span class="text-xs font-bold w-4 text-center">${item.qty}</span>
                        <button onclick="updateQuantity(${idx}, 1)" class="w-6 h-6 flex items-center justify-center text-stone-600 hover:text-berry font-bold">+</button>
                    </div>
                </div>
            `).join('');

            subtotalEl.textContent = `$${subtotal.toFixed(2)} MXN`;
            shippingEl.textContent = shipping === 0 ? 'GRATIS' : `$${shipping.toFixed(2)} MXN`;
            totalEl.textContent = `$${total.toFixed(2)} MXN`;
            document.getElementById('confirm-pay-btn-text').textContent = `Confirmar y Pagar $${total.toFixed(2)} MXN`;

            lucide.createIcons();
        }

        function goToCheckout() {
            if (cart.length === 0) return;
            document.getElementById('cart-step-items').classList.add('hidden');
            document.getElementById('cart-step-payment').classList.remove('hidden');
            document.getElementById('cart-drawer-title').textContent = 'Pago Seguro';
        }

        function backToCart() {
            document.getElementById('cart-step-payment').classList.add('hidden');
            document.getElementById('cart-step-items').classList.remove('hidden');
            document.getElementById('cart-drawer-title').textContent = 'Tu Bolsa Boutique';
        }

        function selectPaymentMethod(method) {
            selectedPayment = method;
            document.querySelectorAll('.pay-method-btn').forEach(btn => {
                btn.classList.remove('border-2', 'border-berry', 'bg-rosePastel/30');
                btn.classList.add('border', 'border-stone-200');
            });

            const activeBtn = document.getElementById(`pay-tab-${method}`);
            activeBtn.classList.remove('border', 'border-stone-200');
            activeBtn.classList.add('border-2', 'border-berry', 'bg-rosePastel/30');

            ['card', 'transfer', 'cash'].forEach(m => {
                document.getElementById(`payment-fields-${m}`).classList.toggle('hidden', m !== method);
            });
        }

        function processPayment(event) {
            event.preventDefault();
            const orderId = 'DE-' + Math.floor(100000 + Math.random() * 900000);
            const address = document.getElementById('checkout-address').value;
            const totalText = document.getElementById('cart-total').textContent;
            const dateStr = new Date().toLocaleDateString('es-MX', { year: 'numeric', month: 'long', day: 'numeric' });
            const methodNames = { card: 'Tarjeta Bancaria', transfer: 'Transferencia SPEI', cash: 'Pago Contra Entrega' };

            userOrders.unshift({ id: orderId, date: dateStr, total: totalText, itemsCount: cart.reduce((s, i) => s + i.qty, 0) });
            renderUserOrders();

            document.getElementById('receipt-content').innerHTML = `
                <div class="text-center border-b border-dashed border-stone-300 pb-4">
                    <span class="inline-flex items-center justify-center w-10 h-10 rounded-full bg-emerald-100 text-emerald-700 mb-2">
                        <i data-lucide="check" class="w-5 h-5"></i>
                    </span>
                    <h4 class="font-serif text-2xl font-bold text-cocoa">Orden Confirmada</h4>
                    <p class="text-stone-500">Folio de Seguimiento: <strong class="text-berry">${orderId}</strong></p>
                </div>
                <div class="space-y-1.5 text-stone-600">
                    <p><strong>Fecha:</strong> ${dateStr}</p>
                    <p><strong>Método de Pago:</strong> ${methodNames[selectedPayment]}</p>
                    <p><strong>Entrega en:</strong> ${address}</p>
                </div>
                <div class="border-t border-b border-stone-100 py-3 space-y-1.5">
                    ${cart.map(i => `<div class="flex justify-between"><span>${i.qty}x ${i.name}</span><span class="font-semibold">$${(i.price * i.qty).toFixed(2)}</span></div>`).join('')}
                </div>
                <div class="flex justify-between text-sm font-bold text-cocoa pt-1">
                    <span>Total Pagado:</span>
                    <span class="text-berry">${totalText}</span>
                </div>
            `;

            cart = [];
            discountApplied = false;
            updateCartUI();

            document.getElementById('cart-step-payment').classList.add('hidden');
            document.getElementById('cart-step-receipt').classList.remove('hidden');
            document.getElementById('cart-drawer-title').textContent = 'Comprobante Digital';
            lucide.createIcons();
            showToast(`¡Orden ${orderId} procesada con éxito!`);
        }

        function resetAfterOrder() {
            document.getElementById('cart-step-receipt').classList.add('hidden');
            document.getElementById('cart-step-items').classList.remove('hidden');
            document.getElementById('cart-drawer-title').textContent = 'Tu Bolsa Boutique';
            closeModal('cart-modal');
        }

        function switchAuthMode(mode) {
            authMode = mode;
            const tabLogin = document.getElementById('tab-login');
            const tabRegister = document.getElementById('tab-register');
            const fieldName = document.getElementById('field-name');
            const title = document.getElementById('auth-title');
            const submitBtn = document.getElementById('auth-submit-btn');

            if (mode === 'login') {
                tabLogin.classList.add('bg-white', 'text-cocoa', 'shadow-sm');
                tabLogin.classList.remove('text-stone-500');
                tabRegister.classList.remove('bg-white', 'text-cocoa', 'shadow-sm');
                tabRegister.classList.add('text-stone-500');
                fieldName.classList.add('hidden');
                title.textContent = 'Acceso VIP Dulce Encanto';
                submitBtn.textContent = 'Entrar a mi Cuenta';
            } else {
                tabRegister.classList.add('bg-white', 'text-cocoa', 'shadow-sm');
                tabRegister.classList.remove('text-stone-500');
                tabLogin.classList.remove('bg-white', 'text-cocoa', 'shadow-sm');
                tabLogin.classList.add('text-stone-500');
                fieldName.classList.remove('hidden');
                title.textContent = 'Únete al Club Dulce Encanto';
                submitBtn.textContent = 'Crear mi Cuenta VIP';
            }
        }

        function handleAuthSubmit(event) {
            event.preventDefault();
            const email = document.getElementById('auth-email').value;
            const nameInput = document.getElementById('auth-name').value;
            const displayName = authMode === 'register' && nameInput.trim() !== '' ? nameInput.trim() : email.split('@')[0];

            currentUser = { name: displayName, email };
            document.getElementById('user-display-name').textContent = currentUser.name;
            document.getElementById('profile-name').textContent = currentUser.name;
            document.getElementById('profile-email').textContent = currentUser.email;
            document.getElementById('profile-avatar').textContent = currentUser.name.charAt(0).toUpperCase();

            renderUserOrders();
            document.getElementById('auth-form-view').classList.add('hidden');
            document.getElementById('auth-profile-view').classList.remove('hidden');

            closeModal('auth-modal');
            showToast(`Bienvenido(a) a Dulce Encanto VIP, ${currentUser.name}.`);
        }

        function renderUserOrders() {
            const list = document.getElementById('user-orders-list');
            if (userOrders.length === 0) return;
            list.innerHTML = userOrders.map(o => `
                <div class="p-3 rounded-xl bg-cream border border-stone-200 flex justify-between items-center">
                    <div>
                        <p class="font-bold text-cocoa">${o.id}</p>
                        <p class="text-[11px] text-stone-500">${o.date} • ${o.itemsCount} art.</p>
                    </div>
                    <span class="font-bold text-berry">${o.total}</span>
                </div>
            `).join('');
        }

        function logoutUser() {
            currentUser = null;
            document.getElementById('user-display-name').textContent = 'Acceso VIP';
            document.getElementById('auth-profile-view').classList.add('hidden');
            document.getElementById('auth-form-view').classList.remove('hidden');
            closeModal('auth-modal');
            showToast('Sesión cerrada correctamente.');
        }

        function openModal(modalId) {
            if (modalId === 'wishlist-modal') renderWishlistModal();
            document.getElementById(modalId).classList.remove('hidden');
            document.body.style.overflow = 'hidden';
            lucide.createIcons();
        }

        function closeModal(modalId) {
            document.getElementById(modalId).classList.add('hidden');
            document.body.style.overflow = '';
        }

        function toggleMobileMenu() {
            document.getElementById('mobile-menu').classList.toggle('hidden');
        }

        function showToast(message) {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            toast.className = 'bg-cocoa text-cream px-5 py-3.5 rounded-2xl shadow-2xl text-xs font-medium flex items-center gap-3 border border-stone-700 pointer-events-auto animate-modal';
            toast.innerHTML = `<span class="w-2 h-2 rounded-full bg-goldLight shrink-0"></span><span>${message}</span>`;
            container.appendChild(toast);

            setTimeout(() => {
                toast.style.opacity = '0';
                toast.style.transform = 'translateY(10px)';
                toast.style.transition = 'all 0.3s ease';
                setTimeout(() => toast.remove(), 300);
            }, 3500);
        }
    </script>
</body>
</html>
```
