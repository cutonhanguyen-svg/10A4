<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
    <title>Hệ Thống Bình Chọn Trực Tuyến</title>
    <!-- Tải Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com/3.4.17"></script>
    <!-- Tải Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Tải Lucide Icons -->
    <script src="https://cdn.jsdelivr.net/npm/lucide@0.460.0/dist/umd/lucide.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/qrcode-generator@1.4.4/qrcode.js"></script>
    
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        primary: {
                            50: '#eef2ff',
                            100: '#e0e7ff',
                            200: '#c7d2fe',
                            300: '#a5b4fc',
                            400: '#818cf8',
                            500: '#6366f1',
                            600: '#4f46e5',
                            700: '#4338ca',
                            800: '#3730a3',
                            900: '#312e81',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        :root { box-sizing: border-box; padding-top: env(safe-area-inset-top, 0px); padding-bottom: env(safe-area-inset-bottom, 0px); }
        html { scroll-padding-top: env(safe-area-inset-top, 0px); }
        /* Tùy chỉnh thanh cuộn mượt mà */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(156, 163, 175, 0.5);
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: rgba(156, 163, 175, 0.8);
        }

        /* Hiệu ứng chọn thẻ */
        .student-card {
            transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .student-card:hover {
            transform: translateY(-3px);
        }
        .student-card:active {
            transform: scale(0.98);
        }
        
        /* Hiệu ứng ánh kim cho huy chương */
        .medal-gold {
            background: linear-gradient(135deg, #fef08a 0%, #eab308 50%, #ca8a04 100%);
        }
        .medal-silver {
            background: linear-gradient(135deg, #f1f5f9 0%, #94a3b8 50%, #64748b 100%);
        }
        .medal-bronze {
            background: linear-gradient(135deg, #fed7aa 0%, #d97706 50%, #9a3412 100%);
        }

        @keyframes pulse-ring {
            0% { transform: scale(0.95); opacity: 0.7; }
            50% { transform: scale(1.05); opacity: 0.3; }
            100% { transform: scale(0.95); opacity: 0.7; }
        }
        .live-dot {
            animation: pulse-ring 2s infinite;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 dark:bg-slate-950 dark:text-slate-100 min-h-screen flex flex-col transition-colors duration-300 selection:bg-indigo-500 selection:text-white">

    <!-- Thanh điều hướng / Header -->
    <header class="sticky top-0 z-30 bg-white/80 dark:bg-slate-900/80 backdrop-blur-lg border-b border-slate-200/80 dark:border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3.5">
            <div class="flex flex-wrap items-center justify-between gap-3">
                <!-- Tiêu đề có thể chỉnh sửa -->
                <div class="flex items-center gap-3 flex-1 min-w-[240px]">
                    <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-indigo-500 to-purple-600 flex items-center justify-center text-white shadow-md shadow-indigo-500/20 shrink-0">
                        <i data-lucide="vote" class="w-5 h-5"></i>
                    </div>
                    <div class="flex-1 min-w-0">
                        <div class="flex items-center gap-2 group">
                            <input 
                                type="text" 
                                id="pollTitleInput" 
                                value="BÌNH CHỌN HỌC SINH TIÊU BIỂU LỚP 10A4" 
                                aria-label="Tiêu đề cuộc bình chọn"
                                class="font-bold text-lg sm:text-xl bg-transparent border-b border-transparent hover:border-slate-300 dark:hover:border-slate-700 focus:border-indigo-500 focus:outline-none truncate w-full text-slate-900 dark:text-white transition-colors"
                                title="Nhấp để sửa tiêu đề cuộc bình chọn"
                            />
                            <i data-lucide="pencil" class="w-4 h-4 text-slate-400 opacity-60 group-hover:opacity-100 shrink-0 pointer-events-none"></i>
                        </div>
                        <div class="flex flex-wrap items-center gap-2 sm:gap-3 text-xs text-slate-500 dark:text-slate-400 mt-0.5">
                            <span id="connectionStatus" class="inline-flex items-center gap-1.5 font-medium text-emerald-600 dark:text-emerald-400">
                                <span class="w-2 h-2 rounded-full bg-emerald-500 live-dot"></span>
                                Đang kết nối...
                            </span>
                            <span>•</span>
                            <span id="roomCodeDisplay" class="font-mono font-semibold text-slate-700 dark:text-slate-300 bg-slate-100 dark:bg-slate-800 px-1.5 py-0.5 rounded">Phòng: ...</span>
                            <span>•</span>
                            <span id="totalVotesBadge" class="font-semibold text-indigo-600 dark:text-indigo-400">0 phiếu bầu</span>
                        </div>
                    </div>
                </div>

                <!-- Các nút chức năng nhanh -->
                <div class="flex items-center gap-2">
                    <button id="openShareBtn" class="inline-flex items-center gap-2 px-3.5 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-semibold text-sm shadow-sm shadow-emerald-500/20 transition-colors" title="Chia sẻ link và mã QR cho mọi người cùng bình chọn">
                        <i data-lucide="share-2" class="w-4 h-4"></i>
                        <span>Mời bình chọn</span>
                    </button>
                    <button id="toggleDarkBtn" class="p-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-slate-600 dark:text-slate-300 transition-colors" title="Chuyển giao diện Sáng / Tối">
                        <i data-lucide="moon" class="w-5 h-5 dark:hidden"></i>
                        <i data-lucide="sun" class="w-5 h-5 hidden dark:block text-amber-400"></i>
                    </button>
                    <button id="openSettingsBtn" class="inline-flex items-center gap-2 px-3.5 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200 font-medium text-sm transition-colors">
                        <i data-lucide="settings-2" class="w-4 h-4"></i>
                        <span class="hidden sm:inline">Cài đặt</span>
                    </button>
                    <button id="exportResultsBtn" class="inline-flex items-center gap-2 px-3.5 py-2.5 rounded-xl bg-indigo-50 hover:bg-indigo-100 dark:bg-indigo-950/60 dark:hover:bg-indigo-900/60 text-indigo-600 dark:text-indigo-300 font-medium text-sm transition-colors border border-indigo-200/60 dark:border-indigo-800/60">
                        <i data-lucide="download" class="w-4 h-4"></i>
                        <span class="hidden sm:inline">Xuất kết quả</span>
                    </button>
                </div>
            </div>
        </div>
    </header>

    <!-- Nội dung chính -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 pb-28">
        
        <!-- Bảng Xếp Hạng Top 3 Nổi Bật -->
        <section id="leaderboardSection" class="mb-8">
            <div class="flex items-center justify-between mb-3">
                <h2 class="text-sm font-bold uppercase tracking-wider text-slate-500 dark:text-slate-400 flex items-center gap-2">
                    <i data-lucide="trophy" class="w-4 h-4 text-amber-500"></i>
                    Bảng Vàng Dẫn Đầu (Top 3)
                </h2>
                <button id="toggleLeaderboardBtn" class="text-xs font-medium text-indigo-600 dark:text-indigo-400 hover:underline">
                    Thu gọn
                </button>
            </div>
            
            <div id="top3Container" class="grid grid-cols-1 md:grid-cols-3 gap-4">
                <!-- Render Top 3 bằng JS -->
            </div>
        </section>

        <!-- Thanh Công Cụ Tìm Kiếm, Bộ Lọc & Sắp Xếp -->
        <section class="bg-white dark:bg-slate-900 rounded-2xl p-4 shadow-sm border border-slate-200/80 dark:border-slate-800 mb-6">
            <div class="flex flex-col lg:flex-row gap-3 justify-between">
                <!-- Ô tìm kiếm -->
                <div class="relative flex-1">
                    <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none"></i>
                    <input 
                        type="text" 
                        id="searchInput" 
                        placeholder="Tìm tên học sinh (VD: Gia Bao, Ngoc Han, Kim Xuyen...)" 
                        class="w-full pl-10 pr-10 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800/80 border border-slate-200 dark:border-slate-700 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/40 focus:border-indigo-500 transition-all"
                    />
                    <button id="clearSearchBtn" class="hidden absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600 dark:hover:text-slate-200 p-1">
                        <i data-lucide="x" class="w-4 h-4"></i>
                    </button>
                </div>

                <!-- Bộ lọc & Sắp xếp -->
                <div class="flex flex-wrap items-center gap-2">
                    <!-- Nhóm nút lọc -->
                    <div class="inline-flex p-1 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200/50 dark:border-slate-700/50">
                        <button data-filter="all" class="filter-btn active px-3 py-1.5 rounded-lg text-xs font-semibold bg-white dark:bg-slate-700 text-indigo-600 dark:text-indigo-300 shadow-sm transition-all">
                            Tất cả (42)
                        </button>
                        <button data-filter="selected" class="filter-btn px-3 py-1.5 rounded-lg text-xs font-semibold text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white transition-all">
                            Đang chọn (<span id="selectedFilterCount">0</span>)
                        </button>
                        <button data-filter="voted" class="filter-btn px-3 py-1.5 rounded-lg text-xs font-semibold text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white transition-all">
                            Có phiếu
                        </button>
                    </div>

                    <!-- Nút sắp xếp -->
                    <button id="sortToggleBtn" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200 text-xs font-semibold transition-colors">
                        <i data-lucide="arrow-up-down" class="w-3.5 h-3.5 text-indigo-500"></i>
                        <span id="sortLabel">Thứ tự gốc (1-42)</span>
                    </button>
                </div>
            </div>

            <!-- Thông tin chế độ bình chọn hiện tại -->
            <div class="mt-3 pt-3 border-t border-slate-100 dark:border-slate-800/80 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-500 dark:text-slate-400">
                <div class="flex items-center gap-2">
                    <span class="px-2 py-0.5 rounded-md bg-indigo-50 dark:bg-indigo-950 text-indigo-600 dark:text-indigo-300 font-semibold" id="voteModeBadge">
                        Chế độ: Chọn tối đa 1 người
                    </span>
                    <span id="voteInstructionText">Nhấp vào thẻ học sinh để chọn, sau đó bấm <strong>Gửi phiếu bầu</strong> ở thanh dưới cùng.</span>
                </div>
                <div id="userVotedStatus" class="hidden text-emerald-600 dark:text-emerald-400 font-medium flex items-center gap-1">
                    <i data-lucide="check-circle-2" class="w-3.5 h-3.5"></i>
                    <span>Bạn đã gửi phiếu bầu trong phiên này</span>
                </div>
            </div>
        </section>

        <!-- Lưới Danh Sách Học Sinh -->
        <section>
            <div id="studentsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-3.5">
                <!-- Các thẻ học sinh sẽ được tạo tự động tại đây -->
            </div>

            <!-- Thông báo khi không tìm thấy kết quả -->
            <div id="emptyState" class="hidden py-16 text-center bg-white dark:bg-slate-900 rounded-2xl border border-dashed border-slate-300 dark:border-slate-700">
                <div class="w-14 h-14 rounded-full bg-slate-100 dark:bg-slate-800 flex items-center justify-center mx-auto mb-3 text-slate-400">
                    <i data-lucide="user-x" class="w-7 h-7"></i>
                </div>
                <h3 class="font-semibold text-base text-slate-800 dark:text-slate-200">Không tìm thấy học sinh phù hợp</h3>
                <p class="text-sm text-slate-500 dark:text-slate-400 mt-1">Thử thay đổi từ khóa tìm kiếm hoặc chuyển sang bộ lọc "Tất cả".</p>
                <button id="resetFilterBtn" class="mt-4 px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-medium transition-colors">
                    Xem toàn bộ danh sách
                </button>
            </div>
        </section>
    </main>

    <!-- Thanh Action Nổi Phía Dưới (Gửi Phiếu Bầu) -->
    <div id="floatingVoteBar" class="fixed bottom-4 left-1/2 -translate-x-1/2 z-40 w-[94%] max-w-2xl transition-all duration-300">
        <div class="bg-slate-900/95 dark:bg-slate-800/95 backdrop-blur-md text-white px-4 py-3 sm:px-6 sm:py-3.5 rounded-2xl shadow-2xl border border-slate-700/80 flex items-center justify-between gap-4">
            <div class="flex items-center gap-3 min-w-0">
                <div class="w-9 h-9 rounded-xl bg-indigo-500/20 border border-indigo-400/30 flex items-center justify-center text-indigo-300 font-bold text-sm shrink-0" id="selectedCountCircle">
                    0
                </div>
                <div class="min-w-0">
                    <p class="text-sm font-semibold truncate" id="selectedSummaryTitle">Chưa chọn ứng cử viên nào</p>
                    <p class="text-xs text-slate-400 truncate" id="selectedSummaryNames">Nhấp vào thẻ học sinh để lựa chọn</p>
                </div>
            </div>
            
            <div class="flex items-center gap-2 shrink-0">
                <button id="clearSelectionBtn" class="hidden px-3 py-2 rounded-xl text-xs font-medium text-slate-300 hover:text-white hover:bg-slate-700/70 transition-colors">
                    Bỏ chọn
                </button>
                <button id="submitVoteBtn" disabled class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-gradient-to-r from-indigo-500 to-purple-600 hover:from-indigo-600 hover:to-purple-700 disabled:opacity-40 disabled:cursor-not-allowed text-white font-semibold text-sm shadow-lg shadow-indigo-500/25 transition-all">
                    <i data-lucide="send" class="w-4 h-4"></i>
                    <span>Gửi phiếu bầu</span>
                </button>
            </div>
        </div>
    </div>

    <!-- Modal Cài Đặt & Quản Lý -->
    <div id="settingsModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-950/60 backdrop-blur-sm">
        <div class="bg-white dark:bg-slate-900 rounded-2xl max-w-md w-full p-6 shadow-2xl border border-slate-200 dark:border-slate-800">
            <div class="flex items-center justify-between pb-4 border-b border-slate-100 dark:border-slate-800">
                <h3 class="font-bold text-lg flex items-center gap-2">
                    <i data-lucide="sliders" class="w-5 h-5 text-indigo-500"></i>
                    Cài đặt & Quản lý Bình chọn
                </h3>
                <button id="closeSettingsBtn" class="p-1.5 rounded-lg text-slate-400 hover:text-slate-600 dark:hover:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-800">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <div class="py-5 space-y-5">
                <!-- Số lượng chọn tối đa -->
                <div>
                    <label class="block text-sm font-semibold mb-2">Số lượng học sinh được chọn mỗi lượt</label>
                    <div class="grid grid-cols-4 gap-2">
                        <button type="button" data-max="1" class="max-select-btn py-2 px-3 rounded-xl border text-sm font-semibold transition-all">1 người</button>
                        <button type="button" data-max="3" class="max-select-btn py-2 px-3 rounded-xl border text-sm font-semibold transition-all">3 người</button>
                        <button type="button" data-max="5" class="max-select-btn py-2 px-3 rounded-xl border text-sm font-semibold transition-all">5 người</button>
                        <button type="button" data-max="99" class="max-select-btn py-2 px-3 rounded-xl border text-sm font-semibold transition-all">Không giới hạn</button>
                    </div>
                </div>

                <!-- Chế độ bấm bình chọn -->
                <div class="flex items-center justify-between p-3.5 rounded-xl bg-slate-50 dark:bg-slate-800/60 border border-slate-200/60 dark:border-slate-700/60">
                    <div>
                        <p class="text-sm font-semibold">Bình chọn nhanh 1 chạm</p>
                        <p class="text-xs text-slate-500 dark:text-slate-400">Cộng trực tiếp 1 phiếu ngay khi nhấp vào thẻ</p>
                    </div>
                    <label class="relative inline-flex items-center cursor-pointer">
                        <input type="checkbox" id="instantVoteToggle" class="sr-only peer">
                        <div class="w-11 h-6 bg-slate-300 peer-focus:outline-none rounded-full peer dark:bg-slate-700 peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-gray-300 after:border after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-indigo-600"></div>
                    </label>
                </div>

                <!-- Chống bình chọn trùng lặp trên mỗi thiết bị -->
                <div class="flex items-center justify-between p-3.5 rounded-xl bg-slate-50 dark:bg-slate-800/60 border border-slate-200/60 dark:border-slate-700/60">
                    <div>
                        <p class="text-sm font-semibold">Giới hạn 1 lần bầu / thiết bị</p>
                        <p class="text-xs text-slate-500 dark:text-slate-400">Tắt để cho phép một thiết bị bầu nhiều lần</p>
                    </div>
                    <label class="relative inline-flex items-center cursor-pointer">
                        <input type="checkbox" id="singleVotePerDeviceToggle" class="sr-only peer" checked>
             
