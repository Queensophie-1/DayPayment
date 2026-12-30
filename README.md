<!DOCTYPE html>
<html lang="zh-HK">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>店鋪每日埋數系統</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Noto+Sans+TC:wght@400;500;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        body { font-family: 'Inter', 'Noto Sans TC', sans-serif; background-color: #f3f4f6; }
        input[type=number]::-webkit-inner-spin-button, 
        input[type=number]::-webkit-outer-spin-button { -webkit-appearance: none; margin: 0; }
        input[type=number] { -moz-appearance: textfield; }
        .tab-active { border-bottom: 3px solid #2563eb; color: #2563eb; font-weight: 700; }
    </style>
</head>
<body class="text-gray-800 min-h-screen pb-16">

    <!-- 頂部導航欄 -->
    <header class="bg-white shadow-sm sticky top-0 z-30">
        <div class="max-w-3xl mx-auto px-4 py-3 flex items-center justify-between">
            <div class="flex items-center space-x-2">
                <div class="bg-blue-600 text-white p-2 rounded-lg">
                    <i class="fa-solid fa-cash-register text-lg"></i>
                </div>
                <h1 class="text-lg sm:text-xl font-bold tracking-tight text-gray-900">店鋪每日埋數系統</h1>
            </div>
            <button onclick="openSettingsModal()" class="text-gray-500 hover:text-blue-600 p-2 rounded-full hover:bg-gray-100 transition" title="系統設定">
                <i class="fa-solid fa-gear text-lg"></i>
            </button>
        </div>
        <div class="max-w-3xl mx-auto px-4 flex border-t border-gray-100">
            <button id="tabBtnForm" onclick="switchTab('form')" class="flex-1 py-3 text-center text-sm sm:text-base transition tab-active">
                <i class="fa-solid fa-pen-to-square mr-1"></i> 每日埋數
            </button>
            <button id="tabBtnHistory" onclick="switchTab('history')" class="flex-1 py-3 text-center text-sm sm:text-base text-gray-500 hover:text-gray-700 transition">
                <i class="fa-solid fa-chart-line mr-1"></i> 歷史與月結
            </button>
        </div>
    </header>

    <!-- Toast 提示框 -->
    <div id="toast" class="fixed top-20 left-1/2 transform -translate-x-1/2 z-50 hidden transition-opacity duration-300">
        <div id="toastContent" class="px-5 py-3 rounded-xl shadow-lg text-white font-medium text-sm flex items-center space-x-2">
            <i id="toastIcon" class="fa-solid fa-circle-check"></i>
            <span id="toastMsg">操作成功</span>
        </div>
    </div>

    <main class="max-w-3xl mx-auto px-4 mt-5">

        <!-- 未設定 API 提示條 -->
        <div id="apiWarning" class="hidden mb-4 bg-amber-50 border border-amber-200 text-amber-800 px-4 py-3 rounded-xl text-sm flex items-start justify-between">
            <div class="flex items-start space-x-2">
                <i class="fa-solid fa-triangle-exclamation mt-0.5 text-amber-500"></i>
                <div>
                    <p class="font-bold">尚未連結 Google Sheets</p>
                    <p class="text-xs mt-0.5">你目前仍可正常計算及複製 WhatsApp 文字。如需自動上傳及查詢歷史，請按右上角齒輪貼上 Web App 網址。</p>
                </div>
            </div>
            <button onclick="openSettingsModal()" class="text-amber-700 underline text-xs font-semibold ml-2 whitespace-nowrap">去設定</button>
        </div>

        <!-- ==================== 分頁一：每日埋數表單 ==================== -->
        <section id="sectionForm" class="space-y-5">
            <form id="closingForm" onsubmit="return false;" class="space-y-5">
                
                <!-- 基本資料 -->
                <div class="bg-white rounded-2xl shadow-sm p-5 border border-gray-100 space-y-4">
                    <h2 class="text-base font-bold text-gray-800 border-b pb-2 flex items-center">
                        <i class="fa-solid fa-store text-blue-600 mr-2"></i> 基本資料
                    </h2>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-1">分店 <span class="text-red-500">*</span></label>
                            <div class="grid grid-cols-2 gap-2">
                                <label class="cursor-pointer">
                                    <input type="radio" name="branch" value="上環" class="peer sr-only" required>
                                    <div class="text-center py-2.5 px-3 rounded-xl border border-gray-200 text-sm font-medium text-gray-600 peer-checked:bg-blue-600 peer-checked:text-white peer-checked:border-blue-600 transition">上環</div>
                                </label>
                                <label class="cursor-pointer">
                                    <input type="radio" name="branch" value="九龍城" class="peer sr-only" required>
                                    <div class="text-center py-2.5 px-3 rounded-xl border border-gray-200 text-sm font-medium text-gray-600 peer-checked:bg-orange-500 peer-checked:text-white peer-checked:border-orange-500 transition">九龍城</div>
                                </label>
                            </div>
                        </div>
                        <div>
                            <label for="staffName" class="block text-sm font-medium text-gray-700 mb-1">埋數同事 <span class="text-red-500">*</span></label>
                            <input type="text" id="staffName" required placeholder="請輸入姓名"
                                class="w-full rounded-xl border border-gray-300 px-3 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 transition">
                        </div>
                        <div>
                            <label for="closingDate" class="block text-sm font-medium text-gray-700 mb-1">埋數日子 <span class="text-red-500">*</span></label>
                            <input type="date" id="closingDate" required
                                class="w-full rounded-xl border border-gray-300 px-3 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 transition bg-white">
                        </div>
                    </div>
                </div>

                <!-- 收入項目 -->
                <div class="bg-white rounded-2xl shadow-sm p-5 border border-gray-100 space-y-4">
                    <h2 class="text-base font-bold text-gray-800 border-b pb-2 flex items-center justify-between">
                        <span><i class="fa-solid fa-coins text-emerald-600 mr-2"></i> 收入項目 (HK$)</span>
                        <span class="text-xs font-normal text-gray-400">留空自動當作 $0</span>
                    </h2>
                    <div class="grid grid-cols-2 sm:grid-cols-3 gap-3 sm:gap-4" id="incomeFields"></div>
                </div>

                <!-- 支出、總計與純文字記錄 -->
                <div class="bg-white rounded-2xl shadow-sm p-5 border border-gray-100 space-y-4">
                    <h2 class="text-base font-bold text-gray-800 border-b pb-2 flex items-center">
                        <i class="fa-solid fa-file-invoice-dollar text-rose-500 mr-2"></i> 支出與總計
                    </h2>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div>
                            <label for="expense" class="block text-sm font-medium text-gray-700 mb-1">支出 (HK$)</label>
                            <div class="relative">
                                <span class="absolute left-3 top-2.5 text-gray-400 text-sm">$</span>
                                <input type="number" step="0.01" min="0" id="expense" oninput="calculateTotal()" placeholder="0"
                                    class="w-full rounded-xl border border-rose-200 bg-rose-50/30 pl-7 pr-3 py-2.5 text-sm font-semibold text-rose-600 focus:outline-none focus:ring-2 focus:ring-rose-400 transition">
                            </div>
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-1">總營業額 (自動計算)</label>
                            <div class="w-full rounded-xl bg-blue-50 border border-blue-200 px-4 py-2 text-lg font-bold text-blue-700 flex items-center justify-between">
                                <span class="text-xs font-medium text-blue-500">HK$</span>
                                <span id="totalRevenueDisplay">0.00</span>
                            </div>
                        </div>
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                        <div>
                            <label for="completedOrders" class="block text-sm font-medium text-gray-700 mb-1">完成單 (純文字記錄)</label>
                            <textarea id="completedOrders" rows="2" oninput="updatePreview()" placeholder="輸入完成單記錄..."
                                class="w-full rounded-xl border border-gray-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 transition"></textarea>
                        </div>
                        <div>
                            <label for="expectedOrders" class="block text-sm font-medium text-gray-700 mb-1">預計單 (純文字記錄)</label>
                            <textarea id="expectedOrders" rows="2" oninput="updatePreview()" placeholder="輸入預計單記錄..."
                                class="w-full rounded-xl border border-gray-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 transition"></textarea>
                        </div>
                    </div>
                </div>

                <!-- 按鈕區 -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-1">
                    <button type="button" onclick="copyWhatsAppText()"
                        class="w-full py-3.5 px-4 bg-emerald-600 hover:bg-emerald-700 active:scale-[0.98] text-white font-bold rounded-xl shadow-md shadow-emerald-200 flex items-center justify-center space-x-2 transition">
                        <i class="fa-brands fa-whatsapp text-xl"></i>
                        <span>複製 WhatsApp 埋數文字</span>
                    </button>
                    <button type="button" id="btnSubmit" onclick="submitToGoogleSheets()"
                        class="w-full py-3.5 px-4 bg-blue-600 hover:bg-blue-700 active:scale-[0.98] text-white font-bold rounded-xl shadow-md shadow-blue-200 flex items-center justify-center space-x-2 transition">
                        <i class="fa-solid fa-cloud-arrow-up text-lg"></i>
                        <span>上傳至 Google Sheets</span>
                    </button>
                </div>

                <!-- 預覽 WhatsApp 文字 -->
                <div class="bg-gray-100 rounded-2xl p-4 border border-gray-200">
                    <div class="flex items-center justify-between mb-2">
                        <span class="text-xs font-bold text-gray-500 uppercase tracking-wider">WhatsApp 文字即時預覽</span>
                        <button type="button" onclick="resetForm()" class="text-xs text-gray-500 hover:text-red-500 transition">
                            <i class="fa-solid fa-rotate-left mr-1"></i> 清空重填
                        </button>
                    </div>
                    <pre id="whatsappPreview" class="text-xs sm:text-sm text-gray-700 whitespace-pre-wrap font-mono bg-white p-3 rounded-xl border border-gray-200 leading-relaxed"></pre>
                </div>
            </form>
        </section>

        <!-- ==================== 分頁二：歷史紀錄與清晰月結 ==================== -->
        <section id="sectionHistory" class="hidden space-y-5">
            <div class="bg-white rounded-2xl shadow-sm p-5 border border-gray-100 space-y-4">
                <h2 class="text-base font-bold text-gray-800 border-b pb-2 flex items-center">
                    <i class="fa-solid fa-magnifying-glass text-blue-600 mr-2"></i> 查詢條件
                </h2>
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                    <div>
                        <label class="block text-xs font-medium text-gray-500 mb-1">選擇分店</label>
                        <select id="queryBranch" class="w-full rounded-xl border border-gray-300 px-3 py-2.5 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-blue-500">
                            <option value="全部">全部 (上環 + 九龍城)</option>
                            <option value="上環">上環</option>
                            <option value="九龍城">九龍城</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-medium text-gray-500 mb-1">開始日期</label>
                        <input type="date" id="startDate" class="w-full rounded-xl border border-gray-300 px-3 py-2.5 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-blue-500">
                    </div>
                    <div>
                        <label class="block text-xs font-medium text-gray-500 mb-1">結束日期</label>
                        <input type="date" id="endDate" class="w-full rounded-xl border border-gray-300 px-3 py-2.5 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-blue-500">
                    </div>
                </div>
                <div class="flex flex-wrap gap-2">
                    <button type="button" onclick="setQuickDate('thisMonth')" class="text-xs bg-gray-100 hover:bg-gray-200 text-gray-700 px-3 py-1.5 rounded-lg transition">本月</button>
                    <button type="button" onclick="setQuickDate('lastMonth')" class="text-xs bg-gray-100 hover:bg-gray-200 text-gray-700 px-3 py-1.5 rounded-lg transition">上月</button>
                    <button type="button" onclick="setQuickDate('last7Days')" class="text-xs bg-gray-100 hover:bg-gray-200 text-gray-700 px-3 py-1.5 rounded-lg transition">過去 7 日</button>
                </div>
                <button type="button" onclick="fetchHistory()" id="btnQuery"
                    class="w-full py-3 bg-blue-600 hover:bg-blue-700 text-white font-bold rounded-xl shadow-sm transition flex items-center justify-center space-x-2">
                    <i class="fa-solid fa-search"></i>
                    <span>查詢紀錄與計算月結</span>
                </button>
            </div>

            <div id="summaryContainer" class="hidden space-y-4">
                <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
                    <div class="bg-blue-600 text-white rounded-2xl p-4 shadow-sm">
                        <p class="text-xs text-blue-100 mb-1">期內總營業額</p>
                        <p class="text-lg sm:text-xl font-bold" id="sumTotalRevenue">$0</p>
                    </div>
                    <div class="bg-rose-500 text-white rounded-2xl p-4 shadow-sm">
                        <p class="text-xs text-rose-100 mb-1">期內總支出</p>
                        <p class="text-lg sm:text-xl font-bold" id="sumTotalExpense">$0</p>
                    </div>
                    <div class="bg-emerald-600 text-white rounded-2xl p-4 shadow-sm">
                        <p class="text-xs text-emerald-100 mb-1">總實收 (營業額-支出)</p>
                        <p class="text-lg sm:text-xl font-bold" id="sumNetRevenue">$0</p>
                    </div>
                    <div class="bg-white border border-gray-200 text-gray-800 rounded-2xl p-4 shadow-sm">
                        <p class="text-xs text-gray-500 mb-1">埋數日數 (筆數)</p>
                        <p class="text-lg sm:text-xl font-bold" id="sumCount">0 筆</p>
                    </div>
                </div>

                <div class="bg-white rounded-2xl shadow-sm p-5 border border-gray-100">
                    <div class="flex items-center justify-between border-b pb-2 mb-3">
                        <h3 class="text-sm font-bold text-gray-800">各項目期內總計</h3>
                        <button onclick="copySummaryWhatsApp()" class="text-xs text-emerald-600 hover:underline font-medium">
                            <i class="fa-brands fa-whatsapp mr-1"></i>複製月結文字
                        </button>
                    </div>
                    <div id="breakdownGrid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-2.5 text-sm"></div>
                </div>

                <div class="bg-white rounded-2xl shadow-sm border border-gray-100 overflow-hidden">
                    <div class="p-4 border-b border-gray-100">
                        <h3 class="text-sm font-bold text-gray-800">詳細每日紀錄</h3>
                    </div>
                    <div class="overflow-x-auto">
                        <table class="w-full text-left text-xs sm:text-sm whitespace-nowrap">
                            <thead class="bg-gray-50 text-gray-600 font-semibold border-b">
                                <tr>
                                    <th class="px-4 py-3">日期</th>
                                    <th class="px-3 py-3">分店</th>
                                    <th class="px-3 py-3">同事</th>
                                    <th class="px-3 py-3 text-right">總營業額</th>
                                    <th class="px-3 py-3 text-right">現金</th>
                                    <th class="px-3 py-3 text-right">支出</th>
                                    <th class="px-3 py-3 text-right">淨額</th>
                                    <th class="px-3 py-3 text-center">操作</th>
                                </tr>
                            </thead>
                            <tbody id="historyTableBody" class="divide-y divide-gray-100"></tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- 刪除確認 Modal -->
    <div id="deleteModal" class="fixed inset-0 bg-black/50 z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-sm w-full p-6 shadow-xl space-y-4">
            <div class="flex items-center space-x-3 text-rose-600">
                <div class="bg-rose-100 p-2.5 rounded-full">
                    <i class="fa-solid fa-trash-can text-lg"></i>
                </div>
                <h3 class="text-lg font-bold text-gray-900">確認刪除紀錄？</h3>
            </div>
            <p class="text-sm text-gray-600 leading-relaxed" id="deleteModalDesc">
                確定要刪除此筆埋數紀錄嗎？此操作會同步刪除 Google Sheets 內的資料，且無法復原。
            </p>
            <div class="flex justify-end space-x-2 pt-2">
                <button onclick="closeDeleteModal()" class="px-4 py-2 text-sm text-gray-600 hover:bg-gray-100 rounded-xl transition">取消</button>
                <button id="btnConfirmDelete" onclick="confirmDelete()" class="px-5 py-2 text-sm bg-rose-600 hover:bg-rose-700 text-white font-bold rounded-xl transition flex items-center space-x-1">
                    <span>確定刪除</span>
                </button>
            </div>
        </div>
    </div>

    <!-- 設定 Modal -->
    <div id="settingsModal" class="fixed inset-0 bg-black/50 z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-xl space-y-4">
            <div class="flex items-center justify-between border-b pb-3">
                <h3 class="text-lg font-bold text-gray-900">Google Sheets 連線設定</h3>
                <button onclick="closeSettingsModal()" class="text-gray-400 hover:text-gray-600">
                    <i class="fa-solid fa-xmark text-xl"></i>
                </button>
            </div>
            <div class="space-y-2">
                <label class="block text-sm font-medium text-gray-700">Google Apps Script Web App 網址</label>
                <input type="url" id="gasUrlInput" placeholder="https://script.google.com/macros/s/..."
                    class="w-full rounded-xl border border-gray-300 px-3 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500">
                <p class="text-xs text-gray-500 leading-relaxed">
                    請將配套嘅 <code>Code.gs</code> 貼上至 Google Sheets 嘅 Apps Script 並部署為「網頁應用程式」，再將網址貼於此處。
                </p>
            </div>
            <div class="flex justify-end space-x-2 pt-2">
                <button onclick="closeSettingsModal()" class="px-4 py-2 text-sm text-gray-600 hover:bg-gray-100 rounded-xl transition">取消</button>
                <button onclick="saveSettings()" class="px-5 py-2 text-sm bg-blue-600 hover:bg-blue-700 text-white font-bold rounded-xl transition">儲存設定</button>
            </div>
        </div>
    </div>

    <script>
        const PAYMENT_FIELDS = [
            { id: 'cash', label: '現金', icon: 'fa-money-bill-wave', color: 'text-green-600' },
            { id: 'deposit', label: '按金', icon: 'fa-hand-holding-dollar', color: 'text-teal-600' },
            { id: 'octopus', label: '八達通', icon: 'fa-credit-card', color: 'text-orange-500' },
            { id: 'master', label: 'Master', icon: 'fa-brands fa-cc-mastercard', color: 'text-red-500' },
            { id: 'visa', label: 'Visa', icon: 'fa-brands fa-cc-visa', color: 'text-blue-700' },
            { id: 'ae', label: 'AE', icon: 'fa-brands fa-cc-amex', color: 'text-sky-500' },
            { id: 'alipay', label: '支付寶', icon: 'fa-brands fa-alipay', color: 'text-blue-500' },
            { id: 'wechat', label: '微信', icon: 'fa-brands fa-weixin', color: 'text-green-500' },
            { id: 'online', label: '網上過數', icon: 'fa-building-columns', color: 'text-indigo-600' },
            { id: 'payme', label: 'Payme', icon: 'fa-mobile-screen-button', color: 'text-rose-500' },
            { id: 'unionpay', label: '銀聯', icon: 'fa-credit-card', color: 'text-red-600' },
            { id: 'yunshanfu', label: '雲閃付', icon: 'fa-qrcode', color: 'text-red-500' },
            { id: 'yindii', label: 'Yindii', icon: 'fa-leaf', color: 'text-emerald-500' },
            { id: 'foodpanda', label: 'Foodpanda', icon: 'fa-motorcycle', color: 'text-pink-500' },
            { id: 'keeta', label: 'Keeta', icon: 'fa-bag-shopping', color: 'text-yellow-500' }
        ];

        let lastSummaryData = null;
        let currentHistoryRows = [];
        let pendingDeleteTarget = null;
        const DEFAULT_GAS_URL = 'https://script.google.com/macros/s/AKfycbzv1MEcv-ZXdvdC7yIemY3VWeB4P0dpNxs42jCscBzag_x_wnmwV_MRk-tGGY38UXkqFw/exec';

        window.onload = function() {
            renderIncomeFields();
            setTodayDate();
            setQuickDate('thisMonth');
            checkApiUrl();
            updatePreview();

            document.querySelectorAll('input[name="branch"]').forEach(el => el.addEventListener('change', updatePreview));
            document.getElementById('staffName').addEventListener('input', updatePreview);
            document.getElementById('closingDate').addEventListener('change', updatePreview);
        };

        function renderIncomeFields() {
            const container = document.getElementById('incomeFields');
            container.innerHTML = PAYMENT_FIELDS.map(f => `
                <div>
                    <label for="${f.id}" class="block text-xs sm:text-sm font-medium text-gray-700 mb-1">
                        <i class="fa-solid ${f.icon} ${f.color} mr-1 w-4 text-center"></i>${f.label}
                    </label>
                    <div class="relative">
                        <span class="absolute left-3 top-2.5 text-gray-400 text-xs">$</span>
                        <input type="number" step="0.01" min="0" id="${f.id}" oninput="calculateTotal()" placeholder="0"
                            class="w-full rounded-xl border border-gray-200 bg-gray-50/50 pl-6 pr-2.5 py-2 text-sm font-medium text-gray-800 focus:outline-none focus:bg-white focus:ring-2 focus:ring-blue-500 transition">
                    </div>
                </div>
            `).join('');
        }

        function setTodayDate() {
            const today = new Date().toISOString().split('T')[0];
            document.getElementById('closingDate').value = today;
        }

        function getApiUrl() {
            return localStorage.getItem('GAS_WEB_APP_URL') || DEFAULT_GAS_URL;
        }

        function checkApiUrl() {
            const warning = document.getElementById('apiWarning');
            if (!getApiUrl()) warning.classList.remove('hidden');
            else warning.classList.add('hidden');
        }

        function switchTab(tab) {
            const formSec = document.getElementById('sectionForm');
            const histSec = document.getElementById('sectionHistory');
            const btnForm = document.getElementById('tabBtnForm');
            const btnHist = document.getElementById('tabBtnHistory');

            if (tab === 'form') {
                formSec.classList.remove('hidden');
                histSec.classList.add('hidden');
                btnForm.classList.add('tab-active');
                btnForm.classList.remove('text-gray-500');
                btnHist.classList.remove('tab-active');
                btnHist.classList.add('text-gray-500');
            } else {
                formSec.classList.add('hidden');
                histSec.classList.remove('hidden');
                btnHist.classList.add('tab-active');
                btnHist.classList.remove('text-gray-500');
                btnForm.classList.remove('tab-active');
                btnForm.classList.add('text-gray-500');
            }
        }

        function getFormData() {
            const branchEl = document.querySelector('input[name="branch"]:checked');
            const branch = branchEl ? branchEl.value : '';
            const staff = document.getElementById('staffName').value.trim();
            const date = document.getElementById('closingDate').value;
            const data = { branch, staff, date };
            let totalRevenue = 0;

            PAYMENT_FIELDS.forEach(f => {
                const val = parseFloat(document.getElementById(f.id).value) || 0;
                data[f.id] = val;
                totalRevenue += val;
            });

            data.expense = parseFloat(document.getElementById('expense').value) || 0;
            data.totalRevenue = Math.round(totalRevenue * 100) / 100;
            data.completedOrders = document.getElementById('completedOrders').value.trim();
            data.expectedOrders = document.getElementById('expectedOrders').value.trim();
            return data;
        }

        function calculateTotal() {
            const data = getFormData();
            document.getElementById('totalRevenueDisplay').textContent = data.totalRevenue.toLocaleString('en-HK', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
            updatePreview();
        }

        function generateWhatsAppText(data) {
            const fmt = (n) => Number(n).toLocaleString('en-HK', { minimumFractionDigits: 0, maximumFractionDigits: 2 });
            return `店鋪每日埋數紙
分店：${data.branch || '(未選擇)'}
埋數同事：${data.staff || '(未填寫)'}
埋數日子：${data.date || ''}

現金：${fmt(data.cash)}
按金：${fmt(data.deposit)}
八達通：${fmt(data.octopus)}
Master：${fmt(data.master)}
Visa：${fmt(data.visa)}
AE：${fmt(data.ae)}
支付寶：${fmt(data.alipay)}
微信：${fmt(data.wechat)}
網上過數：${fmt(data.online)}
Payme：${fmt(data.payme)}
銀聯：${fmt(data.unionpay)}
雲閃付：${fmt(data.yunshanfu)}
Yindii：${fmt(data.yindii)}
Foodpanda：${fmt(data.foodpanda)}
Keeta：${fmt(data.keeta)}

支出：${fmt(data.expense)}
總營業額：${fmt(data.totalRevenue)}
完成單：${data.completedOrders}
預計單：${data.expectedOrders}`;
        }

        function updatePreview() {
            document.getElementById('whatsappPreview').textContent = generateWhatsAppText(getFormData());
        }

        function copyToClipboard(text, successMsg) {
            const textarea = document.createElement('textarea');
            textarea.value = text;
            textarea.style.position = 'fixed';
            textarea.style.opacity = '0';
            document.body.appendChild(textarea);
            textarea.select();
            try {
                document.execCommand('copy');
                showToast(successMsg, 'success');
            } catch (err) {
                showToast('複製失敗，請手動選取文字複製', 'error');
            }
            document.body.removeChild(textarea);
        }

        function copyWhatsAppText() {
            const data = getFormData();
            if (!data.branch || !data.staff || !data.date) {
                showToast('請先填寫：分店、埋數同事及日子', 'error');
                return;
            }
            copyToClipboard(generateWhatsAppText(data), '已複製 WhatsApp 埋數文字！');
        }

        function resetForm() {
            PAYMENT_FIELDS.forEach(f => document.getElementById(f.id).value = '');
            document.getElementById('expense').value = '';
            document.getElementById('completedOrders').value = '';
            document.getElementById('expectedOrders').value = '';
            calculateTotal();
            showToast('已清空數字欄位', 'info');
        }

        async function submitToGoogleSheets() {
            const url = getApiUrl();
            if (!url) {
                openSettingsModal();
                showToast('請先設定 Google Apps Script 網址', 'error');
                return;
            }
            const data = getFormData();
            if (!data.branch) return showToast('請選擇分店（上環 / 九龍城）', 'error');
            if (!data.staff) return showToast('請填寫埋數同事姓名', 'error');
            if (!data.date) return showToast('請選擇埋數日子', 'error');

            const btn = document.getElementById('btnSubmit');
            const origHtml = btn.innerHTML;
            btn.disabled = true;
            btn.innerHTML = `<i class="fa-solid fa-spinner fa-spin"></i><span>上傳中...</span>`;

            try {
                const response = await fetch(url, { method: 'POST', body: JSON.stringify(data) });
                const result = await response.json();
                if (result.status === 'success') {
                    showToast(`成功上傳至「${data.branch}」工作表！`, 'success');
                } else {
                    showToast('上傳失敗：' + (result.message || '未知錯誤'), 'error');
                }
            } catch (err) {
                showToast('連線失敗，請檢查網址或權限設定', 'error');
                console.error(err);
            } finally {
                btn.disabled = false;
                btn.innerHTML = origHtml;
            }
        }

        function setQuickDate(type) {
            const now = new Date();
            let start, end;
            const fmtDate = (d) => d.toISOString().split('T')[0];

            if (type === 'thisMonth') {
                start = new Date(now.getFullYear(), now.getMonth(), 1);
                end = new Date(now.getFullYear(), now.getMonth() + 1, 0);
            } else if (type === 'lastMonth') {
                start = new Date(now.getFullYear(), now.getMonth() - 1, 1);
                end = new Date(now.getFullYear(), now.getMonth(), 0);
            } else if (type === 'last7Days') {
                end = new Date();
                start = new Date();
                start.setDate(end.getDate() - 6);
            }
            document.getElementById('startDate').value = fmtDate(start);
            document.getElementById('endDate').value = fmtDate(end);
        }

        async function fetchHistory() {
            const url = getApiUrl();
            if (!url) {
                openSettingsModal();
                showToast('請先設定 Google Apps Script 網址', 'error');
                return;
            }
            const branch = document.getElementById('queryBranch').value;
            const startDate = document.getElementById('startDate').value;
            const endDate = document.getElementById('endDate').value;
            if (!startDate || !endDate) return showToast('請選擇開始及結束日期', 'error');

            const btn = document.getElementById('btnQuery');
            const origHtml = btn.innerHTML;
            btn.disabled = true;
            btn.innerHTML = `<i class="fa-solid fa-spinner fa-spin"></i><span>查詢中...</span>`;

            try {
                const queryUrl = `${url}?branch=${encodeURIComponent(branch)}&startDate=${startDate}&endDate=${endDate}`;
                const response = await fetch(queryUrl);
                const result = await response.json();
                if (result.status === 'success') {
                    renderHistoryAndSummary(result.data, branch, startDate, endDate);
                    showToast(`找到 ${result.data.length} 筆紀錄`, 'success');
                } else {
                    showToast('查詢失敗：' + (result.message || '未知錯誤'), 'error');
                }
            } catch (err) {
                showToast('無法讀取資料，請檢查 API 網址及部署權限', 'error');
                console.error(err);
            } finally {
                btn.disabled = false;
                btn.innerHTML = origHtml;
            }
        }

        function renderHistoryAndSummary(rows, branch, startDate, endDate) {
            currentHistoryRows = rows;
            document.getElementById('summaryContainer').classList.remove('hidden');

            const sums = { totalRevenue: 0, expense: 0 };
            PAYMENT_FIELDS.forEach(f => sums[f.id] = 0);

            rows.forEach(r => {
                sums.totalRevenue += Number(r.totalRevenue) || 0;
                sums.expense += Number(r.expense) || 0;
                PAYMENT_FIELDS.forEach(f => sums[f.id] += Number(r[f.id]) || 0);
            });

            const netRevenue = sums.totalRevenue - sums.expense;
            const fmt = (n) => '$' + Number(n).toLocaleString('en-HK', { minimumFractionDigits: 0, maximumFractionDigits: 2 });

            document.getElementById('sumTotalRevenue').textContent = fmt(sums.totalRevenue);
            document.getElementById('sumTotalExpense').textContent = fmt(sums.expense);
            document.getElementById('sumNetRevenue').textContent = fmt(netRevenue);
            document.getElementById('sumCount').textContent = `${rows.length} 筆`;

            lastSummaryData = { branch, startDate, endDate, count: rows.length, sums, netRevenue };

            document.getElementById('breakdownGrid').innerHTML = PAYMENT_FIELDS.map(f => `
                <div class="bg-gray-50 rounded-xl p-2.5 border border-gray-100 flex justify-between items-center">
                    <span class="text-xs text-gray-500">${f.label}</span>
                    <span class="font-semibold text-gray-800">${fmt(sums[f.id])}</span>
                </div>
            `).join('');

            const tbody = document.getElementById('historyTableBody');
            if (rows.length === 0) {
                tbody.innerHTML = `<tr><td colspan="8" class="text-center py-8 text-gray-400">此日期範圍內沒有埋數紀錄</td></tr>`;
                return;
            }

            tbody.innerHTML = rows.map((r, idx) => {
                const net = (Number(r.totalRevenue) || 0) - (Number(r.expense) || 0);
                const badgeClass = r.branch === '上環' ? 'bg-blue-100 text-blue-700' : 'bg-orange-100 text-orange-700';
                return `
                    <tr class="hover:bg-gray-50">
                        <td class="px-4 py-3 font-medium text-gray-900">${r.date}</td>
                        <td class="px-3 py-3"><span class="px-2 py-0.5 rounded-full text-xs font-medium ${badgeClass}">${r.branch}</span></td>
                        <td class="px-3 py-3 text-gray-600">${r.staff}</td>
                        <td class="px-3 py-3 text-right font-semibold text-blue-700">${fmt(r.totalRevenue)}</td>
                        <td class="px-3 py-3 text-right text-gray-600">${fmt(r.cash)}</td>
                        <td class="px-3 py-3 text-right text-rose-500">${fmt(r.expense)}</td>
                        <td class="px-3 py-3 text-right font-semibold text-emerald-600">${fmt(net)}</td>
                        <td class="px-3 py-3 text-center">
                            <button type="button" onclick="openDeleteModal(${idx})" class="text-rose-500 hover:text-rose-700 hover:bg-rose-50 px-2.5 py-1 rounded-lg transition text-xs font-medium">
                                <i class="fa-solid fa-trash-can mr-1"></i>刪除
                            </button>
                        </td>
                    </tr>
                `;
            }).join('');
        }

        function openDeleteModal(idx) {
            const target = currentHistoryRows[idx];
            if (!target) return;
            pendingDeleteTarget = target;
            document.getElementById('deleteModalDesc').textContent =
                `確定要刪除「${target.branch}」於 ${target.date}（同事：${target.staff}，總營業額：$${Number(target.totalRevenue).toLocaleString('en-HK')}）嘅埋數紀錄嗎？此操作會同步刪除 Google Sheets 雲端資料。`;
            const modal = document.getElementById('deleteModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeDeleteModal() {
            pendingDeleteTarget = null;
            const modal = document.getElementById('deleteModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        async function confirmDelete() {
            if (!pendingDeleteTarget) return;
            const url = getApiUrl();
            if (!url) return showToast('請先設定 Google Apps Script 網址', 'error');

            const btn = document.getElementById('btnConfirmDelete');
            const origHtml = btn.innerHTML;
            btn.disabled = true;
            btn.innerHTML = `<i class="fa-solid fa-spinner fa-spin"></i><span>刪除中...</span>`;

            try {
                const payload = {
                    action: 'delete',
                    branch: pendingDeleteTarget.branch,
                    timestamp: pendingDeleteTarget.timestamp,
                    date: pendingDeleteTarget.date,
                    staff: pendingDeleteTarget.staff
                };
                const response = await fetch(url, { method: 'POST', body: JSON.stringify(payload) });
                const result = await response.json();
                if (result.status === 'success') {
                    showToast('已同步刪除雲端及畫面紀錄！', 'success');
                    const updatedRows = currentHistoryRows.filter(r => r !== pendingDeleteTarget);
                    closeDeleteModal();
                    renderHistoryAndSummary(
                        updatedRows,
                        document.getElementById('queryBranch').value,
                        document.getElementById('startDate').value,
                        document.getElementById('endDate').value
                    );
                } else {
                    showToast('刪除失敗：' + (result.message || '找不到該筆紀錄'), 'error');
                }
            } catch (err) {
                showToast('連線失敗，無法刪除雲端資料', 'error');
                console.error(err);
            } finally {
                btn.disabled = false;
                btn.innerHTML = origHtml;
            }
        }

        function copySummaryWhatsApp() {
            if (!lastSummaryData) return;
            const d = lastSummaryData;
            const fmt = (n) => Number(n).toLocaleString('en-HK', { minimumFractionDigits: 0, maximumFractionDigits: 2 });
            let text = `📊 月結/期結報表\n分店：${d.branch}\n日期：${d.startDate} 至 ${d.endDate}\n埋數筆數：${d.count} 筆\n\n`;
            PAYMENT_FIELDS.forEach(f => text += `${f.label}：$${fmt(d.sums[f.id])}\n`);
            text += `\n總營業額：$${fmt(d.sums.totalRevenue)}\n總支出：$${fmt(d.sums.expense)}\n總實收淨額：$${fmt(d.netRevenue)}`;
            copyToClipboard(text, '已複製月結報表文字！');
        }

        function openSettingsModal() {
            document.getElementById('gasUrlInput').value = getApiUrl();
            document.getElementById('settingsModal').classList.remove('hidden');
            document.getElementById('settingsModal').classList.add('flex');
        }
        function closeSettingsModal() {
            document.getElementById('settingsModal').classList.add('hidden');
            document.getElementById('settingsModal').classList.remove('flex');
        }
        function saveSettings() {
            localStorage.setItem('GAS_WEB_APP_URL', document.getElementById('gasUrlInput').value.trim());
            checkApiUrl();
            closeSettingsModal();
            showToast('設定已儲存！', 'success');
        }

        let toastTimer;
        function showToast(msg, type = 'success') {
            const toast = document.getElementById('toast');
            const content = document.getElementById('toastContent');
            const icon = document.getElementById('toastIcon');
            document.getElementById('toastMsg').textContent = msg;
            content.className = 'px-5 py-3 rounded-xl shadow-lg text-white font-medium text-sm flex items-center space-x-2 ';
            if (type === 'success') { content.classList.add('bg-emerald-600'); icon.className = 'fa-solid fa-circle-check'; }
            else if (type === 'error') { content.classList.add('bg-rose-600'); icon.className = 'fa-solid fa-circle-exclamation'; }
            else { content.classList.add('bg-gray-800'); icon.className = 'fa-solid fa-circle-info'; }
            toast.classList.remove('hidden');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => toast.classList.add('hidden'), 3000);
        }
    </script>
</body>
</html>
