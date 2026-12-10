#   
  
<!DOCTYPE html>  
<html lang="pt-BR">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />  
  <title>Rifa Solidária – Viagem à República Tcheca 🇨🇿</title>  
  <script src="https://cdn.tailwindcss.com"></script>  
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>  
  <link rel="preconnect" href="https://fonts.googleapis.com">  
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>  
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,600;0,700;1,600&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">  
  <style>  
    :root {  
      --cream: #F6EFE2;  
      --cream-dark: #EDE2CE;  
      --forest: #1C3522;  
      --forest-light: #2B4D33;  
      --gold: #C6A259;  
      --gold-light: #DFC385;  
    }  
    body {  
      background-color: var(--cream);  
      color: var(--forest);  
      font-family: 'Plus Jakarta Sans', sans-serif;  
      background-image: radial-gradient(rgba(198, 162, 89, 0.14) 1px, transparent 0);  
      background-size: 24px 24px;  
    }  
    .font-serif-title {  
      font-family: 'Cormorant Garamond', serif;  
    }  
    .gold-border-card {  
      border: 1.5px solid var(--gold);  
      box-shadow: 0 10px 30px -10px rgba(28, 53, 34, 0.12);  
    }  
    .ticket-btn {  
      transition: all 0.18s cubic-bezier(0.22, 1, 0.36, 1);  
    }  
    .ticket-btn:hover:not(:disabled) {  
      transform: translateY(-2px);  
      border-color: var(--forest);  
    }  
    .ticket-selected {  
      background-color: var(--forest) !important;  
      color: var(--cream) !important;  
      border-color: var(--gold) !important;  
      box-shadow: 0 4px 12px rgba(28, 53, 34, 0.28);  
    }  
    .ticket-reserved {  
      background-color: #E2D9C8 !important;  
      color: #8C8270 !important;  
      border-color: #D1C6B2 !important;  
      text-decoration: line-through;  
      cursor: not-allowed;  
    }  
  </style>  
</head>  
<body class="min-h-screen py-6 px-3 sm:px-6">  
  <div class="max-w-3xl mx-auto bg-[#FAF5EB] gold-border-card rounded-2xl p-5 sm:p-9 relative overflow-hidden">  
    <div class="border border-[#C6A259]/60 rounded-xl p-4 sm:p-7">  
      <div class="flex justify-center mb-2">  
        <svg width="210" height="58" viewBox="0 0 210 58" fill="none" xmlns="http://www.w3.org/2000/svg">  
          <path d="M12 46C38 30 66 28 94 34C112 38 128 24 123 11C119 2 106 3 102 12C98 22 109 36 132 38C156 40 180 32 198 20" stroke="#1C3522" stroke-width="1.6" stroke-dasharray="4 4" stroke-linecap="round"/>  
          <path d="M54 27L68 23L62 15L66 14L75 22L86 19C88 18.5 90 19.5 90.5 21C91 22.5 89.5 24 87.5 24.5L76 27.5L71 38L67 39L70 29L57 32L54 36L51 36.5L53 31L49 27.5L52 27L54 27Z" fill="#1C3522"/>  
        </svg>  
      </div>  
  
      <header class="text-center">  
        <h1 class="font-serif-title text-4xl sm:text-5xl font-bold tracking-wide text-[#1C3522] uppercase">  
          Rifa Solidária  
        </h1>  
        <div class="flex items-center justify-center gap-3 my-2.5">  
          <span class="h-[1.5px] w-16 sm:w-24 bg-[#C6A259]"></span>  
          <svg width="18" height="16" viewBox="0 0 24 22" fill="none">  
            <path d="M12 20.5C12 20.5 2 13.8 2 6.8C2 3.8 4.4 1.5 7.3 1.5C9.1 1.5 10.8 2.4 12 3.9C13.2 2.4 14.9 1.5 16.7 1.5C19.6 1.5 22 3.8 22 6.8C22 13.8 12 20.5 12 20.5Z" stroke="#C6A259" stroke-width="1.8"/>  
          </svg>  
          <span class="h-[1.5px] w-16 sm:w-24 bg-[#C6A259]"></span>  
        </div>  
        <p class="font-serif-title italic text-xl sm:text-2xl text-[#1C3522] mt-1">  
          Ajude a <span class="bg-[#EDE2CE] px-2 py-0.5 rounded font-semibold not-italic">Brenda</span> a realizar sua viagem à <span class="bg-[#EDE2CE] px-2 py-0.5 rounded font-semibold">República Tcheca!</span> 🇨🇿  
        </p>  
        <p class="text-sm text-[#2B4D33] mt-2 max-w-lg mx-auto">  
          Obrigada por fazer parte dessa caminhada! Escolha seus números abaixo, faça o Pix e registre sua participação.  
        </p>  
        <div id="sync-status" class="mt-2 inline-flex items-center gap-1.5 text-[11px] font-semibold px-3 py-1 rounded-full bg-[#EDE2CE] text-[#1C3522]">  
          <span class="w-2 h-2 rounded-full bg-emerald-600 inline-block"></span>  
          <span>Sincronizado ao vivo com a planilha</span>  
        </div>  
      </header>  
  
      <section class="mt-7">  
        <div class="flex items-center justify-center gap-3 mb-4">  
          <span class="h-[1px] flex-1 bg-[#1C3522]/25"></span>  
          <span class="bg-[#1C3522] text-[#F6EFE2] text-xs font-bold tracking-[0.2em] uppercase px-5 py-1.5 rounded-full">  
            Prêmios  
          </span>  
          <span class="h-[1px] flex-1 bg-[#1C3522]/25"></span>  
        </div>  
  
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">  
          <div class="bg-[#F6EFE2] border border-[#C6A259] rounded-xl p-4 flex items-center gap-3.5">  
            <div class="w-12 h-12 rounded-full bg-[#1C3522] text-[#F6EFE2] flex items-center justify-center shrink-0 shadow-sm">  
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">  
                <circle cx="12" cy="12" r="8"/>  
                <path d="M5.5 16.5C7.5 18 9.7 18.7 12 18.7C14.3 18.7 16.5 18 18.5 16.5" stroke="#38BDF8" stroke-width="2" stroke-linecap="round"/>  
              </svg>  
            </div>  
            <div>  
              <span class="text-[11px] font-bold uppercase tracking-wider text-[#9A7B3A]">1º Prêmio</span>  
              <h2 class="font-bold text-base text-[#1C3522]">Echo Dot com Alexa</h2>  
              <p class="text-xs text-[#2B4D33]">Smart Speaker com som envolvente</p>  
            </div>  
          </div>  
  
          <div class="bg-[#F6EFE2] border border-[#C6A259] rounded-xl p-4 flex items-center gap-3.5">  
            <div class="w-12 h-12 rounded-full bg-[#1C3522] text-[#F6EFE2] flex items-center justify-center shrink-0 shadow-sm">  
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">  
                <path stroke-linecap="round" stroke-linejoin="round" d="M14.5 4.5L19.5 9.5M4 20l6.5-6.5m0 0l4.5-4.5 2.5 2.5-4.5 4.5m-2.5-2.5l2.5 2.5"/>  
              </svg>  
            </div>  
            <div>  
              <span class="text-[11px] font-bold uppercase tracking-wider text-[#9A7B3A]">2º Prêmio</span>  
              <h2 class="font-bold text-base text-[#1C3522]">Kit Churrasco 8 Peças</h2>  
              <p class="text-xs text-[#2B4D33]">Maleta completa com utensílios inox</p>  
            </div>  
          </div>  
        </div>  
  
        <div class="mt-4 bg-[#1C3522] text-[#F6EFE2] rounded-2xl py-3.5 px-6 text-center shadow-md border border-[#C6A259]/50">  
          <div class="font-serif-title text-3xl sm:text-4xl font-bold tracking-tight">R$ 20,00</div>  
          <div class="flex items-center justify-center gap-2.5 mt-0.5">  
            <span class="h-[1px] w-8 bg-[#C6A259]"></span>  
            <span class="text-[11px] font-semibold tracking-[0.22em] uppercase text-[#DFC385]">Valor por número</span>  
            <span class="h-[1px] w-8 bg-[#C6A259]"></span>  
          </div>  
        </div>  
  
        <div class="mt-3 bg-[#F6EFE2] border border-[#C6A259] rounded-xl py-2.5 px-4 text-center">  
          <p class="text-xs sm:text-sm font-semibold text-[#1C3522]">  
            🗓️ Sorteio: <span class="text-[#9A7B3A] font-bold">21 de dezembro</span> • Resultado divulgado pelo <strong>WhatsApp</strong> e no Instagram <a href="https://instagram.com/bren.cruz15" target="_blank" rel="noopener" class="underline font-bold text-[#1C3522]">@bren.cruz15</a>!  
          </p>  
        </div>  
      </section>  
  
      <section class="mt-8">  
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">  
          <div>  
            <h3 class="font-bold text-lg text-[#1C3522]">1. Escolha seus números (001 a 100)</h3>  
            <p class="text-xs text-[#2B4D33]">Toque nos números desejados para selecionar • Atualiza automaticamente</p>  
          </div>  
          <div class="flex flex-wrap items-center gap-1.5 text-xs">  
            <button type="button" onclick="setFilter('all')" id="filter-all" class="px-2.5 py-1 rounded-md font-semibold bg-[#1C3522] text-[#F6EFE2]">Todos (100)</button>  
            <button type="button" onclick="setFilter('free')" id="filter-free" class="px-2.5 py-1 rounded-md font-semibold bg-[#EDE2CE] text-[#1C3522]">Livres (<span id="free-count">100</span>)</button>  
            <button type="button" onclick="setFilter('taken')" id="filter-taken" class="px-2.5 py-1 rounded-md font-semibold bg-[#EDE2CE] text-[#1C3522]">Reservados</button>  
            <button type="button" onclick="fetchRemoteState(true)" class="px-2.5 py-1 rounded-md font-semibold bg-white border border-[#C6A259] text-[#1C3522]">↻ Atualizar</button>  
          </div>  
        </div>  
  
        <div class="flex flex-wrap items-center gap-4 text-xs text-[#2B4D33] mb-3 bg-[#F6EFE2] px-3 py-2 rounded-lg border border-[#C6A259]/40">  
          <span class="flex items-center gap-1.5"><span class="w-3.5 h-3.5 rounded bg-white border border-[#C6A259] inline-block"></span> Disponível</span>  
          <span class="flex items-center gap-1.5"><span class="w-3.5 h-3.5 rounded bg-[#1C3522] border border-[#C6A259] inline-block"></span> Selecionado</span>  
          <span class="flex items-center gap-1.5"><span class="w-3.5 h-3.5 rounded bg-[#E2D9C8] border border-[#D1C6B2] inline-block"></span> Reservado</span>  
        </div>  
  
        <div id="numbers-grid" class="grid grid-cols-5 sm:grid-cols-10 gap-1.5 sm:gap-2 max-h-[340px] overflow-y-auto p-1.5 bg-[#F6EFE2]/70 rounded-xl border border-[#C6A259]/40"></div>  
  
        <div id="selection-summary" class="mt-4 bg-white border-2 border-[#C6A259] rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">  
          <div>  
            <p class="text-xs font-semibold uppercase tracking-wider text-[#9A7B3A]">Números selecionados</p>  
            <p id="selected-list" class="font-bold text-sm text-[#1C3522] mt-0.5">Nenhum número selecionado ainda</p>  
          </div>  
          <div class="sm:text-right shrink-0">  
            <p class="text-xs text-[#2B4D33]">Total a pagar</p>  
            <p id="total-amount" class="font-serif-title text-2xl font-bold text-[#1C3522]">R$ 0,00</p>  
          </div>  
        </div>  
      </section>  
  
      <section class="mt-8 grid grid-cols-1 md:grid-cols-2 gap-6">  
        <div class="bg-[#F6EFE2] border border-[#C6A259] rounded-xl p-5 flex flex-col justify-between">  
          <div>  
            <h3 class="font-bold text-lg text-[#1C3522]">2. Pagamento via Pix</h3>  
            <p class="text-xs text-[#2B4D33] mt-0.5">Use a chave celular abaixo ou aponte a câmera para o QR Code com o valor calculado.</p>  
  
            <div class="mt-3 bg-white border border-[#C6A259]/70 rounded-lg p-3">  
              <div class="text-[11px] uppercase font-bold text-[#9A7B3A]">Chave Pix (Celular)</div>  
              <div class="flex items-center justify-between gap-2 mt-1">  
                <code id="pix-key-display" class="font-bold text-sm sm:text-base text-[#1C3522]">41987444652</code>  
                <button type="button" onclick="copyPixKey()" class="bg-[#1C3522] hover:bg-[#2B4D33] text-[#F6EFE2] text-xs font-semibold px-3 py-1.5 rounded-lg transition">  
                  Copiar Chave  
                </button>  
              </div>  
              <p class="text-[11px] text-[#2B4D33] mt-1">Favorecida: <strong>Brenda Cruz</strong></p>  
            </div>  
  
            <div class="mt-4 flex flex-col items-center bg-white border border-[#C6A259]/60 rounded-xl p-3">  
              <div id="qrcode-box" class="p-2 bg-white rounded"></div>  
              <p id="qr-caption" class="text-[11px] text-center text-[#2B4D33] mt-2">  
                Selecione números acima para gerar o QR Code com o valor exato.  
              </p>  
              <button type="button" id="copy-payload-btn" onclick="copyPixPayload()" class="hidden mt-2 w-full bg-[#EDE2CE] hover:bg-[#DFC385] text-[#1C3522] text-xs font-bold py-2 px-3 rounded-lg transition">  
                Copiar código Pix Copia e Cola  
              </button>  
            </div>  
          </div>  
          <p id="copy-feedback" class="text-xs font-semibold text-emerald-800 text-center mt-2 h-4"></p>  
        </div>  
  
        <div class="bg-white border border-[#C6A259] rounded-xl p-5 flex flex-col justify-between">  
          <form id="raffle-form" onsubmit="handleFormSubmit(event)" class="space-y-3.5">  
            <div>  
              <h3 class="font-bold text-lg text-[#1C3522]">3. Seus Dados</h3>  
              <p class="text-xs text-[#2B4D33] mt-0.5">Preencha para registrar seus números ao vivo e enviar no WhatsApp.</p>  
            </div>  
  
            <div>  
              <label class="block text-xs font-bold text-[#1C3522] mb-1">Nome completo do comprador *</label>  
              <input type="text" id="buyer-name" required placeholder="Ex: Maria Oliveira" class="w-full px-3 py-2 text-sm rounded-lg border border-[#C6A259] bg-[#FAF5EB] focus:outline-none focus:ring-2 focus:ring-[#1C3522]" />  
            </div>  
  
            <div>  
              <label class="block text-xs font-bold text-[#1C3522] mb-1">Telefone / WhatsApp *</label>  
              <input type="tel" id="buyer-phone" required placeholder="(41) 99999-9999" class="w-full px-3 py-2 text-sm rounded-lg border border-[#C6A259] bg-[#FAF5EB] focus:outline-none focus:ring-2 focus:ring-[#1C3522]" />  
            </div>  
  
            <div>  
              <label class="block text-xs font-bold text-[#1C3522] mb-1">Quem vendeu / indicou? <span class="font-normal text-[#2B4D33]">(opcional)</span></label>  
              <input type="text" id="seller-name" placeholder="Ex: Raphael, Brenda ou nome do amigo" class="w-full px-3 py-2 text-sm rounded-lg border border-[#C6A259] bg-[#FAF5EB] focus:outline-none focus:ring-2 focus:ring-[#1C3522]" />  
            </div>  
  
            <div>  
              <label class="block text-xs font-bold text-[#1C3522] mb-1">Número(s) escolhido(s) *</label>  
              <input type="text" id="chosen-numbers-input" readonly required placeholder="Clique nos números na grade acima" class="w-full px-3 py-2 text-sm font-semibold rounded-lg border border-[#C6A259] bg-[#EDE2CE]/60 text-[#1C3522]" />  
            </div>  
  
            <div>  
              <label class="block text-xs font-bold text-[#1C3522] mb-1">  
                Comprovante de pagamento <span class="font-normal text-[#2B4D33]">(anexe no WhatsApp)</span>  
              </label>  
              <input type="file" id="receipt-file" accept="image/*,.pdf" class="w-full text-xs text-[#2B4D33] file:mr-3 file:py-1.5 file:px-3 file:rounded-lg file:border-0 file:text-xs file:font-semibold file:bg-[#EDE2CE] file:text-[#1C3522] hover:file:bg-[#DFC385]" />  
            </div>  
  
            <button type="submit" id="submit-btn" class="w-full bg-[#1C3522] hover:bg-[#2B4D33] text-[#F6EFE2] font-bold py-3 px-4 rounded-xl shadow-md transition flex items-center justify-center gap-2 text-sm">  
              <span>Registrar & Enviar no WhatsApp</span>  
              <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24"><path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.77-5.764-5.771zm3.392 8.244c-.144.405-.837.774-1.17.824-.299.045-.677.063-1.092-.069-.252-.08-.575-.187-.988-.365-1.739-.751-2.874-2.502-2.961-2.617-.087-.116-.708-.94-.708-1.793s.448-1.273.607-1.446c.159-.173.346-.217.462-.217l.332.006c.106.005.249-.04.39.298.144.347.491 1.2.534 1.287.043.087.072.188.014.304-.058.116-.087.188-.173.289l-.26.304c-.087.086-.177.18-.076.354.101.174.449.741.964 1.201.662.591 1.221.774 1.394.86s.274.072.376-.043c.101-.116.433-.506.549-.68.116-.173.231-.145.39-.087s1.011.477 1.184.564.289.13.332.202c.045.072.045.419-.1.824z"/></svg>  
            </button>  
          </form>  
        </div>  
      </section>  
  
      <footer class="mt-8 pt-4 border-t border-[#C6A259]/40 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-[#2B4D33]">  
        <span>Rifa Solidária • Viagem à República Tcheca 🇨🇿 • Sorteio 21/12 • @bren.cruz15</span>  
        <button type="button" onclick="toggleAdmin()" class="underline hover:text-[#1C3522] font-medium">  
          Área da Brenda (Gerenciar Números)  
        </button>  
      </footer>  
  
      <div id="admin-panel" class="hidden mt-4 bg-[#EDE2CE] border border-[#C6A259] rounded-xl p-4 text-xs">  
        <div class="flex items-center justify-between mb-2">  
          <h4 class="font-bold text-sm text-[#1C3522]">Painel de Controle da Rifa</h4>  
          <button type="button" onclick="exportCSV()" class="bg-[#1C3522] text-[#F6EFE2] px-3 py-1 rounded font-semibold">Baixar Lista (CSV)</button>  
        </div>  
        <p class="text-[#2B4D33] mb-3">Clique em qualquer número abaixo para alternar entre <strong>Reservado</strong> e <strong>Livre</strong> na planilha:</p>  
        <div id="admin-grid" class="grid grid-cols-10 gap-1 mb-3"></div>  
        <div id="registrations-log" class="bg-white rounded-lg p-2.5 border border-[#C6A259]/50 max-h-40 overflow-y-auto space-y-1"></div>  
      </div>  
    </div>  
  </div>  
  
  <div id="confirm-modal" class="hidden fixed inset-0 bg-black/50 backdrop-blur-xs flex items-center justify-center p-4 z-50">  
    <div class="bg-[#FAF5EB] border-2 border-[#C6A259] rounded-2xl max-w-md w-full p-6 text-center shadow-2xl">  
      <div class="w-12 h-12 rounded-full bg-[#1C3522] text-[#DFC385] flex items-center justify-center mx-auto mb-3 text-xl font-bold">✓</div>  
      <h3 class="font-serif-title text-2xl font-bold text-[#1C3522]">Números Reservados na Planilha!</h3>  
      <p id="modal-summary" class="text-sm text-[#2B4D33] mt-2"></p>  
      <p class="text-xs text-[#9A7B3A] mt-3 bg-[#F6EFE2] p-2.5 rounded-lg border border-[#C6A259]/50">  
        Clique no botão abaixo para abrir o WhatsApp da Brenda com os dados preenchidos e anexe o comprovante do Pix na conversa.  
      </p>  
      <div class="mt-4 flex flex-col gap-2">  
        <a id="whatsapp-direct-link" href="#" target="_blank" rel="noopener" class="w-full bg-[#1C3522] hover:bg-[#2B4D33] text-[#F6EFE2] font-bold py-3 px-4 rounded-xl text-sm transition">  
          Abrir WhatsApp e Enviar Agora  
        </a>  
        <button type="button" onclick="closeModal()" class="w-full py-2 text-xs font-semibold text-[#2B4D33] hover:text-[#1C3522]">  
          Fechar  
        </button>  
      </div>  
    </div>  
  </div>  
  
  <script>  
    const TICKET_PRICE = 20;  
    const TOTAL_NUMBERS = 100;  
    const PIX_KEY_RAW = '+5541987444652';  
    const PIX_KEY_DISPLAY = '41987444652';  
    const WHATSAPP_NUMBER = '5541987444652';  
    const SCRIPT_URL = 'https://script.google.com/macros/s/AKfycbxR3Pfi6l8FnDCjAKLAt0Ma4hBfEuC4aOl2FdekKW9xpKDClOno57OtgATuQLwNTkfb/exec';  
  
    let selectedNumbers = new Set();  
    let reservedNumbers = new Set();  
    let registrationDetails = [];  
    let currentFilter = 'all';  
    let currentPixPayload = '';  
    let isSubmitting = false;  
  
    function padNum(n) {  
      return String(n).padStart(3, '0');  
    }  
  
    function formatBRL(val) {  
      return val.toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });  
    }  
  
    function setSyncStatus(text, ok = true) {  
      const el = document.getElementById('sync-status');  
      el.innerHTML = `<span class="w-2 h-2 rounded-full ${ok ? 'bg-emerald-600' : 'bg-amber-500'} inline-block"></span><span>${text}</span>`;  
    }  
  
    async function fetchRemoteState(showToast = false) {  
      try {  
        if (showToast) setSyncStatus('Atualizando números...', true);  
        const res = await fetch(`${SCRIPT_URL}?t=${Date.now()}`, { method: 'GET' });  
        const data = await res.json();  
        if (data && data.ok) {  
          reservedNumbers = new Set((data.reserved || []).map(n => String(n).padStart(3, '0')));  
          registrationDetails = data.details || [];  
          selectedNumbers.forEach(num => {  
            if (reservedNumbers.has(num)) selectedNumbers.delete(num);  
          });  
          renderGrid();  
          setSyncStatus('Sincronizado ao vivo com a planilha', true);  
        }  
      } catch (err) {  
        setSyncStatus('Reconectando à planilha...', false);  
      }  
    }  
  
    function crc16(str) {  
      let crc = 0xFFFF;  
      for (let i = 0; i < str.length; i++) {  
        crc ^= str.charCodeAt(i) << 8;  
        for (let j = 0; j < 8; j++) {  
          if ((crc & 0x8000) !== 0) crc = (crc << 1) ^ 0x1021;  
          else crc <<= 1;  
          crc &= 0xFFFF;  
        }  
      }  
      return crc.toString(16).toUpperCase().padStart(4, '0');  
    }  
  
    function emvField(id, value) {  
      const len = String(value.length).padStart(2, '0');  
      return `${id}${len}${value}`;  
    }  
  
    function buildPixPayload(amount) {  
      const merchantAccount = emvField('00', 'br.gov.bcb.pix') + emvField('01', PIX_KEY_RAW);  
      let payload =  
        emvField('00', '01') +  
        emvField('26', merchantAccount) +  
        emvField('52', '0000') +  
        emvField('53', '986');  
      if (amount > 0) {  
        payload += emvField('54', amount.toFixed(2));  
      }  
      payload +=  
        emvField('58', 'BR') +  
        emvField('59', 'Brenda Cruz') +  
        emvField('60', 'Curitiba') +  
        emvField('62', emvField('05', 'RIFATCHECA')) +  
        '6304';  
      return payload + crc16(payload);  
    }  
  
    function updateQRCode(amount) {  
      const box = document.getElementById('qrcode-box');  
      const caption = document.getElementById('qr-caption');  
      const copyBtn = document.getElementById('copy-payload-btn');  
      box.innerHTML = '';  
      currentPixPayload = buildPixPayload(amount);  
      new QRCode(box, {  
        text: currentPixPayload,  
        width: 148,  
        height: 148,  
        colorDark: '#1C3522',  
        colorLight: '#FFFFFF',  
        correctLevel: QRCode.CorrectLevel.M  
      });  
      if (amount > 0) {  
        caption.innerHTML = `QR Code pronto no valor de <strong>${formatBRL(amount)}</strong>`;  
        copyBtn.classList.remove('hidden');  
      } else {  
        caption.textContent = 'Escaneie para transferir via Pix (ou selecione números para preencher o valor).';  
        copyBtn.classList.add('hidden');  
      }  
    }  
  
    function renderGrid() {  
      const grid = document.getElementById('numbers-grid');  
      grid.innerHTML = '';  
      let freeCount = 0;  
  
      for (let i = 1; i <= TOTAL_NUMBERS; i++) {  
        const code = padNum(i);  
        const isReserved = reservedNumbers.has(code);  
        const isSelected = selectedNumbers.has(code);  
        if (!isReserved) freeCount++;  
  
        if (currentFilter === 'free' && isReserved) continue;  
        if (currentFilter === 'taken' && !isReserved) continue;  
  
        const btn = document.createElement('button');  
        btn.type = 'button';  
        btn.textContent = code;  
        btn.disabled = isReserved;  
        btn.className = 'ticket-btn py-2 rounded-lg text-xs sm:text-sm font-bold border ' +  
          (isReserved  
            ? 'ticket-reserved'  
            : isSelected  
              ? 'ticket-selected'  
              : 'bg-white text-[#1C3522] border-[#C6A259]/70');  
  
        btn.onclick = () => toggleSelectNumber(code);  
        grid.appendChild(btn);  
      }  
  
      document.getElementById('free-count').textContent = freeCount;  
      updateSummary();  
      renderAdminPanel();  
    }  
  
    function toggleSelectNumber(code) {  
      if (reservedNumbers.has(code)) return;  
      if (selectedNumbers.has(code)) selectedNumbers.delete(code);  
      else selectedNumbers.add(code);  
      renderGrid();  
    }  
  
    function updateSummary() {  
      const sorted = Array.from(selectedNumbers).sort();  
      const total = sorted.length * TICKET_PRICE;  
      const listEl = document.getElementById('selected-list');  
      const totalEl = document.getElementById('total-amount');  
      const inputEl = document.getElementById('chosen-numbers-input');  
  
      if (sorted.length === 0) {  
        listEl.textContent = 'Nenhum número selecionado ainda';  
        inputEl.value = '';  
      } else {  
        listEl.textContent = `${sorted.join(', ')} (${sorted.length} ${sorted.length === 1 ? 'bilhete' : 'bilhetes'})`;  
        inputEl.value = sorted.join(', ');  
      }  
      totalEl.textContent = formatBRL(total);  
      updateQRCode(total);  
    }  
  
    function setFilter(filter) {  
      currentFilter = filter;  
      ['all', 'free', 'taken'].forEach(f => {  
        const el = document.getElementById(`filter-${f}`);  
        if (f === filter) {  
          el.className = 'px-2.5 py-1 rounded-md font-semibold bg-[#1C3522] text-[#F6EFE2]';  
        } else {  
          el.className = 'px-2.5 py-1 rounded-md font-semibold bg-[#EDE2CE] text-[#1C3522]';  
        }  
      });  
      renderGrid();  
    }  
  
    function showFeedback(msg) {  
      const el = document.getElementById('copy-feedback');  
      el.textContent = msg;  
      setTimeout(() => { el.textContent = ''; }, 3000);  
    }  
  
    function copyPixKey() {  
      navigator.clipboard.writeText(PIX_KEY_DISPLAY);  
      showFeedback('Chave Pix 41987444652 copiada!');  
    }  
  
    function copyPixPayload() {  
      if (!currentPixPayload) return;  
      navigator.clipboard.writeText(currentPixPayload);  
      showFeedback('Código Pix Copia e Cola copiado!');  
    }  
  
    async function handleFormSubmit(e) {  
      e.preventDefault();  
      if (isSubmitting) return;  
  
      await fetchRemoteState(false);  
      const sorted = Array.from(selectedNumbers).sort();  
      if (sorted.length === 0) {  
        alert('Por favor, selecione pelo menos um número na grade.');  
        return;  
      }  
  
      const conflicts = sorted.filter(n => reservedNumbers.has(n));  
      if (conflicts.length > 0) {  
        alert(`Ops! Alguém acabou de reservar o(s) número(s): ${conflicts.join(', ')}. Escolha outros números disponíveis.`);  
        selectedNumbers.clear();  
        renderGrid();  
        return;  
      }  
  
      const name = document.getElementById('buyer-name').value.trim();  
      const phone = document.getElementById('buyer-phone').value.trim();  
      const seller = document.getElementById('seller-name').value.trim();  
      const receiptInput = document.getElementById('receipt-file');  
      const hasFile = receiptInput.files && receiptInput.files.length > 0;  
      const total = sorted.length * TICKET_PRICE;  
  
      const btn = document.getElementById('submit-btn');  
      isSubmitting = true;  
      btn.disabled = true;  
      btn.innerHTML = '<span>Salvando na planilha...</span>';  
  
      try {  
        await fetch(SCRIPT_URL, {  
          method: 'POST',  
          mode: 'no-cors',  
          headers: { 'Content-Type': 'text/plain;charset=utf-8' },  
          body: JSON.stringify({  
            nome: name,  
            telefone: phone,  
            vendedor: seller || 'Site Direto',  
            numeros: sorted  
          })  
        });  
  
        await new Promise(r => setTimeout(r, 900));  
        await fetchRemoteState(false);  
  
        const msgLines = [  
          `Olá Brenda! Quero confirmar minha participação na *Rifa Solidária – Viagem à República Tcheca* 🇨🇿`,  
          ``,  
          `*Comprador:* ${name}`,  
          `*WhatsApp:* ${phone}`,  
          seller ? `*Vendedor / Indicado por:* ${seller}` : null,  
          `*Número(s) escolhido(s):* ${sorted.join(', ')}`,  
          `*Valor total:* ${formatBRL(total)}`,  
          hasFile ? `_(Vou anexar o comprovante aqui na conversa!)_` : `_(Enviando comprovante do Pix em seguida)_`  
        ].filter(Boolean);  
  
        const waUrl = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(msgLines.join('\n'))}`;  
  
        document.getElementById('modal-summary').innerHTML =  
          `<strong>${name}</strong>, os números <strong>${sorted.join(', ')}</strong> (${formatBRL(total)}) foram salvos na planilha!`;  
        document.getElementById('whatsapp-direct-link').href = waUrl;  
        document.getElementById('confirm-modal').classList.remove('hidden');  
  
        selectedNumbers.clear();  
        document.getElementById('raffle-form').reset();  
        renderGrid();  
      } catch (err) {  
        alert('Não foi possível salvar na planilha agora. Tente novamente em instantes.');  
      } finally {  
        isSubmitting = false;  
        btn.disabled = false;  
        btn.innerHTML = `<span>Registrar & Enviar no WhatsApp</span><svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24"><path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.77-5.764-5.771zm3.392 8.244c-.144.405-.837.774-1.17.824-.299.045-.677.063-1.092-.069-.252-.08-.575-.187-.988-.365-1.739-.751-2.874-2.502-2.961-2.617-.087-.116-.708-.94-.708-1.793s.448-1.273.607-1.446c.159-.173.346-.217.462-.217l.332.006c.106.005.249-.04.39.298.144.347.491 1.2.534 1.287.043.087.072.188.014.304-.058.116-.087.188-.173.289l-.26.304c-.087.086-.177.18-.076.354.101.174.449.741.964 1.201.662.591 1.221.774 1.394.86s.274.072.376-.043c.101-.116.433-.506.549-.68.116-.173.231-.145.39-.087s1.011.477 1.184.564.289.13.332.202c.045.072.045.419-.1.824z"/></svg>`;  
      }  
    }  
  
    function closeModal() {  
      document.getElementById('confirm-modal').classList.add('hidden');  
    }  
  
    function toggleAdmin() {  
      const panel = document.getElementById('admin-panel');  
      if (panel.classList.contains('hidden')) {  
        const pass = prompt('Digite a senha de administração (padrão: brenda2026):');  
        if (pass !== 'brenda2026') {  
          if (pass !== null) alert('Senha incorreta.');  
          return;  
        }  
        panel.classList.remove('hidden');  
        renderAdminPanel();  
      } else {  
        panel.classList.add('hidden');  
      }  
    }  
  
    async function adminToggleNumber(code) {  
      setSyncStatus('Atualizando status na planilha...', true);  
      await fetch(SCRIPT_URL, {  
        method: 'POST',  
        mode: 'no-cors',  
        headers: { 'Content-Type': 'text/plain;charset=utf-8' },  
        body: JSON.stringify({ action: 'toggle', numero: code })  
      });  
      await new Promise(r => setTimeout(r, 800));  
      await fetchRemoteState(false);  
    }  
  
    function renderAdminPanel() {  
      const adminGrid = document.getElementById('admin-grid');  
      if (!adminGrid) return;  
      adminGrid.innerHTML = '';  
      for (let i = 1; i <= TOTAL_NUMBERS; i++) {  
        const code = padNum(i);  
        const isRes = reservedNumbers.has(code);  
        const b = document.createElement('button');  
        b.type = 'button';  
        b.textContent = code;  
        b.className = `py-1 rounded font-bold text-[11px] border ${isRes ? 'bg-[#1C3522] text-[#F6EFE2] border-[#1C3522]' : 'bg-white text-[#1C3522] border-[#C6A259]'}`;  
        b.onclick = () => adminToggleNumber(code);  
        adminGrid.appendChild(b);  
      }  
  
      const logBox = document.getElementById('registrations-log');  
      if (registrationDetails.length === 0) {  
        logBox.innerHTML = '<p class="text-[#2B4D33]">Nenhuma reserva registrada na planilha ainda.</p>';  
      } else {  
        logBox.innerHTML = registrationDetails.map(item =>  
          `<div class="border-b border-[#EDE2CE] pb-1"><strong>${item.numero}</strong> — ${item.nome || 'Sem nome'} (${item.telefone || '-'}) • Vendedor: <em>${item.vendedor || 'Site Direto'}</em> <span class="text-[10px] text-gray-500">[${item.data}]</span></div>`  
        ).join('');  
      }  
    }  
  
    function exportCSV() {  
      const rows = [['Numero', 'Status', 'Comprador', 'Telefone', 'Vendedor', 'Data']];  
      for (let i = 1; i <= TOTAL_NUMBERS; i++) {  
        const code = padNum(i);  
        const isRes = reservedNumbers.has(code);  
        const found = registrationDetails.find(d => d.numero === code);  
        rows.push([  
          code,  
          isRes ? 'Reservado' : 'Livre',  
          found ? found.nome : '',  
          found ? found.telefone : '',  
          found ? found.vendedor : '',  
          found ? found.data : ''  
        ]);  
      }  
      const csv = rows.map(r => r.map(v => `"${String(v).replace(/"/g, '""')}"`).join(',')).join('\n');  
      const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });  
      const url = URL.createObjectURL(blob);  
      const a = document.createElement('a');  
      a.href = url;  
      a.download = 'rifa-republica-tcheca-brenda.csv';  
      a.click();  
    }  
  
    renderGrid();  
    fetchRemoteState(false);  
    setInterval(() => {  
      if (!document.hidden && !isSubmitting) fetchRemoteState(false);  
    }, 15000);  
  </script>  
</body>  
</html>  
