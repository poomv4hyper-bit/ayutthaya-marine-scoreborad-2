# ayutthaya-marine-scoreborad-2
<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>กรมพระนาวิกโยธิน | กระดานแต้ม</title>

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Google Fonts: Charm, Maitree & Noto Sans Thai -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Charm:wght@400;700&family=Maitree:wght@400;500;600;700&family=Noto+Sans+Thai:wght@300;400;500;600;700&display=swap"
    rel="stylesheet"
  />

  <!-- Font Awesome -->
  <link
    rel="stylesheet"
    href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css"
  />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            royal: ['Charm', 'Maitree', 'serif'],
            serifThai: ['Maitree', 'serif'],
            sans: ['Noto Sans Thai', 'sans-serif'],
          },
          colors: {
            ayutthaya: {
              crimson: '#450a0a',
              red: '#7f1d1d',
              teak: '#190b05',
              wood: '#271208',
              gold: '#d4af37',
              goldBright: '#fbbf24',
              parchment: '#f6ebd4',
              parchmentMuted: '#e2cfa9',
            },
          },
        },
      },
    };
  </script>

  <style>
    /* สไตล์พื้นหลังแบบเรียบหรูผสมกลิ่นอายราชสำนักอยุธยา */
    body {
      font-family: 'Noto Sans Thai', sans-serif;
      background-color: #140804;
      background-image:
        radial-gradient(circle at 50% 0%, rgba(127, 29, 29, 0.28), transparent 58%),
        radial-gradient(circle at 85% 20%, rgba(212, 175, 55, 0.08), transparent 40%),
        linear-gradient(180deg, #190a05 0%, #120703 100%);
      color: #f6ebd4;
    }

    /* แถบเลื่อนแบบกลมกลืน */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #1a0b05;
    }
    ::-webkit-scrollbar-thumb {
      background: rgba(212, 175, 55, 0.35);
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: rgba(251, 191, 36, 0.6);
    }

    /* แอนิเมชันแถบกราฟ */
    .chart-bar-fill {
      transition: width 480ms cubic-bezier(0.22, 1, 0.36, 1);
    }
  </style>
</head>
<body class="min-h-screen flex flex-col antialiased selection:bg-[#fbbf24] selection:text-[#1f0d06] overflow-x-hidden">

  <!-- กล่องแจ้งเตือนแบบ Toast -->
  <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2.5 max-w-sm w-[calc(100%-2.5rem)] pointer-events-none"></div>

  <!-- หน้าต่างยืนยันการทำรายการ (Custom Confirm Modal) -->
  <div id="confirm-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 backdrop-blur-xs p-4">
    <div class="bg-[#231007] border border-[#d4af37]/60 rounded-2xl max-w-md w-full p-6 shadow-2xl">
      <div class="flex items-start gap-3.5 mb-4">
        <div class="w-11 h-11 rounded-xl bg-[#4d0f0f] border border-[#d4af37]/50 text-[#fbbf24] flex items-center justify-center shrink-0 mt-0.5">
          <i class="fa-solid fa-scroll text-lg"></i>
        </div>
        <div>
          <h3 id="confirm-modal-title" class="font-royal text-2xl font-bold text-[#fbbf24]">ยืนยันการดำเนินการ</h3>
          <p id="confirm-modal-message" class="text-sm text-[#e2cfa9] mt-1 leading-relaxed"></p>
        </div>
      </div>
      <div class="flex justify-end gap-2.5 pt-2">
        <button
          id="confirm-cancel-btn"
          type="button"
          class="px-4 py-2 rounded-xl bg-[#33180b] hover:bg-[#422010] border border-[#d4af37]/30 text-[#e2cfa9] text-sm font-medium transition cursor-pointer"
        >
          ยกเลิก
        </button>
        <button
          id="confirm-ok-btn"
          type="button"
          class="px-4 py-2 rounded-xl bg-gradient-to-r from-[#991b1b] to-[#7f1d1d] hover:from-[#b91c1c] hover:to-[#991b1b] border border-[#fbbf24]/60 text-[#fef3c7] text-sm font-semibold transition shadow cursor-pointer"
        >
          ยืนยัน
        </button>
      </div>
    </div>
  </div>

  <!-- หน้าต่างเพิ่มหมวดแต้มใหม่ -->
  <div id="add-player-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 backdrop-blur-xs p-4">
    <div class="bg-[#231007] border border-[#d4af37]/65 rounded-2xl max-w-md w-full p-6 shadow-2xl">
      <div class="flex items-center justify-between border-b border-[#d4af37]/25 pb-3.5 mb-4">
        <div class="flex items-center gap-2.5">
          <span class="w-9 h-9 rounded-xl bg-[#4d0f0f] border border-[#d4af37]/50 text-[#fbbf24] flex items-center justify-center">
            <i class="fa-solid fa-plus text-sm"></i>
          </span>
          <h3 class="font-royal text-2xl font-bold text-[#fbbf24]">เพิ่มหมวดแต้มใหม่</h3>
        </div>
        <button
          type="button"
          onclick="closeAddPlayerModal()"
          class="w-8 h-8 rounded-lg text-[#e2cfa9]/70 hover:text-[#fbbf24] hover:bg-[#33180b] transition flex items-center justify-center cursor-pointer"
          aria-label="ปิดหน้าต่าง"
        >
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>

      <form id="add-player-form" class="space-y-4">
        <div>
          <label for="player-name-input" class="block text-xs font-medium text-[#e2cfa9] mb-1.5">
            หมวด / หัวข้อแต้ม <span class="text-rose-400">*</span>
          </label>
          <input
            id="player-name-input"
            type="text"
            required
            maxlength="55"
            placeholder="เช่น แต้มตรวจพลเรือ หรือ ภารกิจรักษาด่านหน้า"
            class="w-full bg-[#150904] border border-[#d4af37]/40 focus:border-[#fbbf24] focus:ring-2 focus:ring-[#fbbf24]/20 rounded-xl px-3.5 py-2.5 text-sm text-[#fef3c7] placeholder-[#e2cfa9]/35 outline-none transition"
          />
        </div>

        <div>
          <label for="player-unit-input" class="block text-xs font-medium text-[#e2cfa9] mb-1.5">
            รายละเอียด / ภารกิจ / หมายเหตุ
          </label>
          <input
            id="player-unit-input"
            type="text"
            maxlength="70"
            placeholder="เช่น เก็บแต้มตามรอบลาดตระเวนหรือผลภารกิจ"
            class="w-full bg-[#150904] border border-[#d4af37]/40 focus:border-[#fbbf24] focus:ring-2 focus:ring-[#fbbf24]/20 rounded-xl px-3.5 py-2.5 text-sm text-[#fef3c7] placeholder-[#e2cfa9]/35 outline-none transition"
          />
        </div>

        <div>
          <label for="player-score-input" class="block text-xs font-medium text-[#e2cfa9] mb-1.5">
            แต้มเริ่มต้น (เลขอารบิก)
          </label>
          <input
            id="player-score-input"
            type="number"
            value="0"
            step="1"
            class="w-full bg-[#150904] border border-[#d4af37]/40 focus:border-[#fbbf24] focus:ring-2 focus:ring-[#fbbf24]/20 rounded-xl px-3.5 py-2.5 text-sm font-semibold text-[#fbbf24] outline-none transition"
          />
        </div>

        <div class="flex justify-end gap-2.5 pt-2">
          <button
            type="button"
            onclick="closeAddPlayerModal()"
            class="px-4 py-2.5 rounded-xl bg-[#33180b] hover:bg-[#422010] border border-[#d4af37]/30 text-[#e2cfa9] text-sm font-medium transition cursor-pointer"
          >
            ยกเลิก
          </button>
          <button
            type="submit"
            class="px-5 py-2.5 rounded-xl bg-gradient-to-r from-[#991b1b] to-[#7f1d1d] hover:from-[#b91c1c] hover:to-[#991b1b] border border-[#fbbf24]/65 text-[#fef3c7] text-sm font-semibold shadow-lg transition flex items-center gap-1.5 cursor-pointer"
          >
            <i class="fa-solid fa-check"></i>
            <span>บันทึกลงกระดานแต้ม</span>
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- หน้าต่างปรับแต้มแบบกำหนดเอง -->
  <div id="custom-score-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 backdrop-blur-xs p-4">
    <div class="bg-[#231007] border border-[#d4af37]/65 rounded-2xl max-w-sm w-full p-6 shadow-2xl">
      <div class="flex items-center justify-between border-b border-[#d4af37]/25 pb-3 mb-4">
        <h3 class="font-royal text-2xl font-bold text-[#fbbf24] flex items-center gap-2">
          <i class="fa-solid fa-sliders text-sm text-[#d4af37]"></i>
          <span>กำหนดคะแนน</span>
        </h3>
        <button
          type="button"
          onclick="closeCustomScoreModal()"
          class="w-8 h-8 rounded-lg text-[#e2cfa9]/70 hover:text-[#fbbf24] hover:bg-[#33180b] transition flex items-center justify-center cursor-pointer"
          aria-label="ปิดหน้าต่าง"
        >
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>

      <p id="custom-score-target" class="text-sm text-[#e2cfa9] mb-3"></p>

      <div class="space-y-4">
        <div>
          <label for="custom-score-input" class="block text-xs text-[#e2cfa9]/80 mb-1.5">
            ระบุจำนวนแต้ม (ใส่เครื่องหมาย - เพื่อลดแต้ม เช่น -10)
          </label>
          <input
            id="custom-score-input"
            type="number"
            step="1"
            placeholder="เช่น 25 หรือ -10"
            class="w-full bg-[#150904] border border-[#d4af37]/45 focus:border-[#fbbf24] focus:ring-2 focus:ring-[#fbbf24]/20 rounded-xl px-3.5 py-2.5 text-base font-semibold text-[#fef3c7] placeholder-[#e2cfa9]/35 outline-none transition"
          />
        </div>

        <div class="grid grid-cols-2 gap-2.5">
          <button
            type="button"
            onclick="applyCustomScore('add')"
            class="py-2.5 px-3 rounded-xl bg-gradient-to-b from-[#b45309] to-[#78350f] hover:from-[#d97706] hover:to-[#92400e] border border-[#fbbf24]/60 text-[#fef3c7] text-sm font-semibold transition flex items-center justify-center gap-1.5 cursor-pointer"
          >
            <i class="fa-solid fa-plus-minus text-xs"></i>
            <span>บวก/ลบจากเดิม</span>
          </button>
          <button
            type="button"
            onclick="applyCustomScore('set')"
            class="py-2.5 px-3 rounded-xl bg-gradient-to-b from-[#7f1d1d] to-[#450a0a] hover:from-[#991b1b] hover:to-[#7f1d1d] border border-[#fbbf24]/60 text-[#fef3c7] text-sm font-semibold transition flex items-center justify-center gap-1.5 cursor-pointer"
          >
            <i class="fa-solid fa-pen text-xs"></i>
            <span>ตั้งค่าคะแนนใหม่</span>
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- 1. ส่วนหัวด้านบน: ล็อกชื่อ 'กรมพระนาวิกโยธิน' + คำโปรยรอง + ช่องอัปโหลดตราว่างเริ่มต้น -->
  <header class="border-b border-[#d4af37]/40 bg-gradient-to-b from-[#3d0a0a] via-[#280b06] to-[#1a0905] shadow-xl">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 py-6 sm:py-8">
      <div class="flex flex-col md:flex-row items-center justify-between gap-6">

        <!-- ฝั่งซ้าย/กลาง: ป้ายสังกัด ชื่อหลัก 'กรมพระนาวิกโยธิน' และคำโปรยรอง -->
        <div class="flex-1 text-center md:text-left min-w-0">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-[#1a0804]/90 border border-[#d4af37]/40 text-[#fbbf24] text-xs font-medium mb-2.5">
            <span class="w-2 h-2 rounded-full bg-[#fbbf24]"></span>
            <span>ทำเนียบราชวงศ์ลพบุรี - กรุงศรีอยุธยา</span>
          </div>

          <!-- ชื่อหลักที่ถูกล็อกไว้ชัดเจน ไม่หายไป -->
          <h1
            id="locked-org-title"
            data-locked-title="กรมพระนาวิกโยธิน"
            class="font-royal text-3xl sm:text-4xl lg:text-5xl font-bold text-[#fbbf24] tracking-wide drop-shadow-[0_2px_10px_rgba(0,0,0,0.85)] select-none"
          >
            กรมพระนาวิกโยธิน
          </h1>

          <!-- คำโปรยรองสไตล์อยุธยา/ราชสำนัก (แก้ไขและบันทึกอัตโนมัติได้) -->
          <div class="mt-2 flex items-center justify-center md:justify-start gap-2">
            <input
              id="subtitle-input"
              type="text"
              value="กระดานบันทึกและนับแต้มรวม กรมพระนาวิกโยธิน • กรุงศรีอยุธยา"
              aria-label="คำโปรยรอง"
              class="w-full max-w-xl bg-transparent hover:bg-[#140703]/50 focus:bg-[#140703]/90 border border-transparent focus:border-[#d4af37]/50 rounded-xl px-2.5 py-1 font-serifThai text-sm sm:text-base text-[#e2cfa9] text-center md:text-left outline-none transition"
            />
            <span class="text-[#d4af37]/60 text-xs shrink-0 hidden sm:inline" title="คลิกเพื่อแก้ไขคำโปรยรอง">
              <i class="fa-solid fa-pen-nib"></i>
            </span>
          </div>
        </div>

        <!-- ฝั่งขวา: ช่องอัปโหลดรูปตราสัญลักษณ์ (เริ่มว่างไว้ เลือก/เปลี่ยน/ลบ ได้ตลอดเวลา) -->
        <div class="flex flex-col items-center shrink-0 gap-2">
          <label
            for="emblem-file-input"
            class="group relative cursor-pointer block"
            title="คลิกเพื่อเลือกรูปตราสัญลักษณ์"
          >
            <div class="w-24 h-24 sm:w-28 sm:h-28 rounded-2xl bg-gradient-to-br from-[#fbbf24]/85 via-[#d4af37]/65 to-[#78350f]/80 p-[2px] shadow-lg transition-transform duration-200 group-hover:scale-[1.03]">
              <div class="w-full h-full rounded-[14px] bg-[#190904] border border-dashed border-[#fbbf24]/45 group-hover:border-[#fbbf24] overflow-hidden flex flex-col items-center justify-center p-2 text-center transition">
                <!-- สถานะว่างเริ่มต้น -->
                <div id="emblem-placeholder" class="flex flex-col items-center justify-center gap-1 text-[#e2cfa9]/80 group-hover:text-[#fbbf24] transition">
                  <i class="fa-solid fa-cloud-arrow-up text-lg sm:text-xl text-[#d4af37]"></i>
                  <span class="text-[11px] leading-tight font-medium">อัปโหลดตรา<br />สัญลักษณ์</span>
                </div>

                <!-- รูปที่ผู้ใช้อัปโหลด -->
                <img
                  id="emblem-preview-img"
                  src=""
                  alt="รูปตราสัญลักษณ์"
                  class="hidden w-full h-full object-contain rounded-xl"
                />
              </div>
            </div>
          </label>
          <input id="emblem-file-input" type="file" accept="image/*" class="hidden" />

          <!-- ปุ่มเปลี่ยนรูป / ลบรูป เมื่อมีการอัปโหลดแล้ว -->
          <div id="emblem-controls" class="hidden items-center gap-2.5 text-xs">
            <label for="emblem-file-input" class="text-[#fbbf24] hover:underline cursor-pointer flex items-center gap-1">
              <i class="fa-solid fa-rotate"></i> เปลี่ยนรูป
            </label>
            <span class="text-[#d4af37]/35">|</span>
            <button
              type="button"
              onclick="clearEmblemImage()"
              class="text-rose-400 hover:text-rose-300 hover:underline cursor-pointer flex items-center gap-1"
            >
              <i class="fa-solid fa-trash-can"></i> ลบรูปออก
            </button>
          </div>
        </div>

      </div>
    </div>
  </header>

  <!-- เนื้อหาหลัก -->
  <main class="max-w-6xl w-full mx-auto px-4 sm:px-6 py-6 sm:py-8 flex-1 space-y-7">

    <!-- 2. แถบสรุปสถานะและเครื่องมือ -->
    <section aria-label="สรุปสถานะและแถบเครื่องมือ" class="space-y-4">
      <!-- การ์ดสรุป 3 ตัวเลขหลัก (เลขอารบิกทั้งหมด) -->
      <div class="grid grid-cols-1 sm:grid-cols-3 gap-3.5 sm:gap-4">
        <div class="bg-[#221007]/95 border border-[#d4af37]/35 rounded-2xl p-4 sm:p-5 flex items-center justify-between shadow-md">
          <div>
            <p class="text-xs text-[#e2cfa9]/75 font-medium">จำนวนหมวดแต้ม</p>
            <p id="stat-total-players" class="text-2xl sm:text-3xl font-bold text-[#fef3c7] mt-1">0</p>
          </div>
          <div class="w-11 h-11 rounded-xl bg-[#450a0a] border border-[#d4af37]/40 text-[#fbbf24] flex items-center justify-center text-lg">
            <i class="fa-solid fa-layer-group"></i>
          </div>
        </div>

        <div class="bg-[#221007]/95 border border-[#d4af37]/45 rounded-2xl p-4 sm:p-5 flex items-center justify-between shadow-md">
          <div>
            <p class="text-xs text-[#e2cfa9]/75 font-medium">แต้มสูงสุดในหมวด</p>
            <p id="stat-top-score" class="text-2xl sm:text-3xl font-bold text-[#fbbf24] mt-1">0</p>
          </div>
          <div class="w-11 h-11 rounded-xl bg-[#4a1c06] border border-[#fbbf24]/50 text-[#fbbf24] flex items-center justify-center text-lg">
            <i class="fa-solid fa-star"></i>
          </div>
        </div>

        <div class="bg-[#221007]/95 border border-[#d4af37]/35 rounded-2xl p-4 sm:p-5 flex items-center justify-between shadow-md">
          <div>
            <p class="text-xs text-[#e2cfa9]/75 font-medium">แต้มรวมทั้งหมด</p>
            <p id="stat-total-score" class="text-2xl sm:text-3xl font-bold text-[#f6ebd4] mt-1">0</p>
          </div>
          <div class="w-11 h-11 rounded-xl bg-[#381607] border border-[#d4af37]/40 text-[#d4af37] flex items-center justify-center text-lg">
            <i class="fa-solid fa-coins"></i>
          </div>
        </div>
      </div>

      <!-- แถบค้นหาและปุ่มควบคุม -->
      <div class="bg-[#200f07]/95 border border-[#d4af37]/35 rounded-2xl p-3.5 sm:p-4 flex flex-col lg:flex-row items-stretch lg:items-center justify-between gap-3 shadow-md">
        <!-- ช่องค้นหา -->
        <div class="relative flex-1">
          <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-[#d4af37]/75 text-sm"></i>
          <input
            id="search-input"
            type="text"
            placeholder="ค้นหาหมวดแต้ม รายละเอียด หรือภารกิจ..."
            class="w-full bg-[#140804] border border-[#d4af37]/35 focus:border-[#fbbf24] focus:ring-2 focus:ring-[#fbbf24]/20 rounded-xl pl-10 pr-9 py-2.5 text-sm text-[#fef3c7] placeholder-[#e2cfa9]/40 outline-none transition"
          />
          <button
            id="clear-search-btn"
            type="button"
            onclick="clearSearch()"
            class="hidden absolute right-3 top-1/2 -translate-y-1/2 text-[#e2cfa9]/60 hover:text-[#fbbf24] text-sm cursor-pointer"
            aria-label="ล้างคำค้นหา"
          >
            <i class="fa-solid fa-circle-xmark"></i>
          </button>
        </div>

        <!-- กลุ่มปุ่มเครื่องมือ -->
        <div class="flex flex-wrap items-center gap-2 sm:gap-2.5">
          <!-- ปุ่มเพิ่มหมวดแต้มใหม่ -->
          <button
            type="button"
            onclick="openAddPlayerModal()"
            class="px-3.5 py-2.5 rounded-xl bg-gradient-to-r from-[#991b1b] to-[#7f1d1d] hover:from-[#b91c1c] hover:to-[#991b1b] border border-[#fbbf24]/65 text-[#fef3c7] text-xs sm:text-sm font-semibold shadow transition flex items-center gap-1.5 cursor-pointer"
          >
            <i class="fa-solid fa-plus"></i>
            <span>เพิ่มหมวดแต้ม</span>
          </button>

          <!-- ปุ่มโหมดแก้ไข / แอดมิน -->
          <button
            id="admin-mode-btn"
            type="button"
            onclick="toggleAdminMode()"
            class="px-3.5 py-2.5 rounded-xl bg-[#2d160b] hover:bg-[#3b1d0e] border border-[#fbbf24]/65 text-[#fbbf24] text-xs sm:text-sm font-semibold transition flex items-center gap-1.5 cursor-pointer"
            title="เปิดหรือปิดปุ่มปรับแต้มและลบรายการ"
          >
            <i id="admin-mode-icon" class="fa-solid fa-lock-open"></i>
            <span id="admin-mode-label">โหมดแก้ไข: เปิด</span>
          </button>

          <!-- ปุ่มคัดลอกสรุปกระดานแต้ม -->
          <button
            type="button"
            onclick="copySummaryAnnouncement()"
            class="px-3.5 py-2.5 rounded-xl bg-gradient-to-r from-[#b45309] to-[#92400e] hover:from-[#d97706] hover:to-[#b45309] border border-[#fbbf24]/60 text-[#fef3c7] text-xs sm:text-sm font-semibold shadow transition flex items-center gap-1.5 cursor-pointer"
          >
            <i class="fa-solid fa-copy"></i>
            <span>คัดลอกสรุปกระดานแต้ม</span>
          </button>

          <!-- ปุ่มรีเซ็ตแต้ม -->
          <button
            type="button"
            onclick="confirmResetScores()"
            class="px-3 py-2.5 rounded-xl bg-[#190a05] hover:bg-[#38140a] border border-[#d4af37]/30 text-[#e2cfa9] text-xs sm:text-sm font-medium transition flex items-center gap-1.5 cursor-pointer"
            title="รีเซ็ตแต้มทั้งหมดเป็น 0"
          >
            <i class="fa-solid fa-rotate-left"></i>
            <span class="hidden sm:inline">รีเซ็ตแต้ม</span>
          </button>
        </div>
      </div>
    </section>

    <!-- 3. แท่นแต้มนำสูงสุด 3 อันดับแรก -->
    <section aria-label="แท่นแต้มนำสูงสุด 3 อันดับแรก">
      <div class="flex items-center justify-between mb-4">
        <div class="flex items-center gap-2.5">
          <span class="w-8 h-8 rounded-lg bg-[#450a0a] border border-[#d4af37]/50 text-[#fbbf24] flex items-center justify-center text-sm">
            <i class="fa-solid fa-crown"></i>
          </span>
          <h2 class="font-royal text-2xl sm:text-3xl font-bold text-[#fbbf24]">
            แท่นแต้มนำ 3 อันดับแรก
          </h2>
        </div>
        <span class="text-xs text-[#e2cfa9]/75 font-medium">เรียงตามแต้มรวมสูงสุด</span>
      </div>

      <div id="podium-grid" class="grid grid-cols-1 md:grid-cols-3 gap-4 items-end">
        <!-- สร้างด้วย JavaScript -->
      </div>
    </section>

    <!-- 4. แผนภูมิเปรียบเทียบแต้ม 1-5 (Top 5 Chart) -->
    <section aria-label="แผนภูมิเปรียบเทียบคะแนน 1-5" class="bg-[#210f07]/95 border border-[#d4af37]/40 rounded-2xl p-5 sm:p-6 shadow-xl">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 border-b border-[#d4af37]/20 pb-4 mb-5">
        <div>
          <h2 class="font-royal text-2xl sm:text-3xl font-bold text-[#fbbf24] flex items-center gap-2.5">
            <i class="fa-solid fa-chart-bar text-lg text-[#d4af37]"></i>
            <span>แผนภูมิเปรียบเทียบแต้มอันดับ 1 - 5</span>
          </h2>
          <p class="text-xs text-[#e2cfa9]/75 mt-0.5">เปรียบเทียบสัดส่วนแต้มของ 5 หมวด/รายการแต้มสูงสุดแบบเรียลไทม์</p>
        </div>
        <div id="chart-max-label" class="text-xs font-semibold text-[#fbbf24] bg-[#150804] border border-[#d4af37]/35 px-3 py-1.5 rounded-xl self-start sm:self-auto">
          แต้มสูงสุด: 0 แต้ม
        </div>
      </div>

      <!-- เส้นสเกลสัดส่วน -->
      <div class="flex items-center justify-between text-[11px] text-[#e2cfa9]/55 mb-3 px-1">
        <span>สเกลเปรียบเทียบ (0%)</span>
        <span>25%</span>
        <span>50%</span>
        <span>75%</span>
        <span>100% (สูงสุด)</span>
      </div>

      <div id="top5-chart-body" class="space-y-4">
        <!-- สร้างด้วย JavaScript -->
      </div>
    </section>

    <!-- 5. ตารางกระดานแต้มทั้งหมด -->
    <section aria-label="ตารางกระดานแต้มทั้งหมด" class="bg-[#210f07]/95 border border-[#d4af37]/40 rounded-2xl overflow-hidden shadow-xl">
      <div class="px-5 sm:px-6 py-4 border-b border-[#d4af37]/25 flex flex-col sm:flex-row sm:items-center justify-between gap-2 bg-[#291309]/70">
        <div class="flex items-center gap-2.5">
          <i class="fa-solid fa-table-list text-[#fbbf24]"></i>
          <h2 class="font-royal text-2xl sm:text-3xl font-bold text-[#fbbf24]">
            กระดานแต้มทั้งหมด
          </h2>
        </div>
        <span id="table-count-label" class="text-xs text-[#e2cfa9]/80">แสดง 0 รายการ</span>
      </div>

      <div class="overflow-x-auto">
        <table class="w-full text-left border-collapse">
          <thead>
            <tr class="border-b border-[#d4af37]/25 bg-[#180a05] text-xs font-semibold text-[#d4af37] uppercase tracking-wider">
              <th class="py-3.5 px-4 sm:px-6 w-20 text-center">ลำดับ</th>
              <th class="py-3.5 px-4">หมวด / หัวข้อแต้มและรายละเอียดภารกิจ</th>
              <th class="py-3.5 px-4 text-right">แต้มรวม</th>
              <th id="table-actions-header" class="py-3.5 px-4 sm:px-6 text-right">ปรับแต้ม / จัดการ</th>
            </tr>
          </thead>
          <tbody id="leaderboard-tbody" class="divide-y divide-[#d4af37]/15 text-sm">
            <!-- สร้างด้วย JavaScript -->
          </tbody>
        </table>
      </div>
    </section>

  </main>

  <!-- 6. ส่วนท้ายหน้าเว็บ -->
  <footer class="border-t border-[#d4af37]/35 bg-[#140804] py-6 px-4 text-center mt-4">
    <div class="max-w-6xl mx-auto flex flex-col items-center gap-1.5">
      <p class="text-xs text-[#e2cfa9]/70 font-serifThai">
        กรมพระนาวิกโยธิน • กระดานแต้มสไตล์กรุงศรีอยุธยา
      </p>
      <p class="font-royal text-lg sm:text-xl text-[#fbbf24] tracking-wide">
        พัฒนาโดย ออกญา กฤติชาวารีพิพิธอัครธรรมจักร
      </p>
    </div>
  </footer>

  <!-- ช่องซ่อนสำหรับคัดลอกข้อความลงคลิปบอร์ด -->
  <textarea id="clipboard-box" class="sr-only" aria-hidden="true"></textarea>

  <script>
    // =========================================================================
    // 1. ค่าคงที่และสถานะแอปพลิเคชัน (ใช้เลขอารบิกทั้งหมด)
    // =========================================================================
    const LOCKED_ORG_NAME = 'กรมพระนาวิกโยธิน';
    const DEFAULT_SUBTITLE = 'กระดานบันทึกและนับแต้มรวม กรมพระนาวิกโยธิน • กรุงศรีอยุธยา';

    const STORAGE_KEYS = {
      players: 'rachawonlop_marines_scoreboard_v2',
      subtitle: 'rachawonlop_marines_subtitle_v1',
      emblem: 'rachawonlop_marines_emblem_v1',
      adminMode: 'rachawonlop_marines_admin_mode_v1',
    };

    const INITIAL_PLAYERS = [
      { id: 't_1', name: 'แต้มตรวจพลเรือและกระบวนพยุหยาตรา', unit: 'ภารกิจตรวจความพร้อมทางน้ำ', score: 150 },
      { id: 't_2', name: 'แต้มรักษาด่านหน้าและป้อมชายฝั่ง', unit: 'ภารกิจเฝ้าระวังแนวรบ', score: 130 },
      { id: 't_3', name: 'แต้มฝึกยุทธวิธีนาวิกโยธิน', unit: 'การซ้อมรบสะเทินน้ำสะเทินบก', score: 110 },
      { id: 't_4', name: 'แต้มสนับสนุนเสบียงและยุทโธปกรณ์', unit: 'ภารกิจส่งกำลังบำรุงกองทัพ', score: 95 },
      { id: 't_5', name: 'แต้มลาดตระเวนลำน้ำเจ้าพระยา', unit: 'ภารกิจรักษาความสงบเส้นทางน้ำ', score: 80 },
      { id: 't_6', name: 'แต้มรายงานเวรยามและข่าวกรอง', unit: 'การสรุปผลปฏิบัติการประจำวัน', score: 65 },
    ];

    let state = {
      players: [],
      searchQuery: '',
      isAdminMode: true,
      customScorePlayerId: null,
      pendingConfirmFn: null,
    };

    // =========================================================================
    // 2. ฟังก์ชันช่วยจัดรูปแบบตัวเลขและข้อความปลอดภัย
    // =========================================================================
    function formatArabicNumber(value) {
      const num = Number(value);
      return Number.isFinite(num) ? num.toLocaleString('en-US') : '0';
    }

    function escapeHtml(text) {
      const div = document.createElement('div');
      div.textContent = text == null ? '' : String(text);
      return div.innerHTML;
    }

    function enforceLockedHeading() {
      const titleEl = document.getElementById('locked-org-title');
      if (titleEl && titleEl.textContent !== LOCKED_ORG_NAME) {
        titleEl.textContent = LOCKED_ORG_NAME;
      }
    }

    // =========================================================================
    // 3. การโหลดและบันทึกข้อมูลลง localStorage
    // =========================================================================
    function loadSavedState() {
      enforceLockedHeading();

      try {
        const savedSubtitle = localStorage.getItem(STORAGE_KEYS.subtitle);
        if (savedSubtitle && savedSubtitle.trim()) {
          document.getElementById('subtitle-input').value = savedSubtitle;
        }
      } catch (err) {
        console.warn('อ่านรายการกระดานแต้มจาก localStorage ไม่สำเร็จ:', err);
      }

      state.players = INITIAL_PLAYERS.map((p) => ({ ...p }));
      savePlayers();
    }

    function savePlayers() {
      try {
        localStorage.setItem(STORAGE_KEYS.players, JSON.stringify(state.players));
      } catch (err) {
        console.warn('บันทึกข้อมูลกระดานแต้มไม่สำเร็จ:', err);
      }
    }

    function getSortedPlayers() {
      return [...state.players].sort((a, b) => {
        if (b.score !== a.score) return b.score - a.score;
        return a.name.localeCompare(b.name, 'th');
      });
    }

    // =========================================================================
    // 4. ระบบ Toast แจ้งเตือนและ Modal ยืนยัน
    // =========================================================================
    function showToast(message, variant = 'info') {
      const container = document.getElementById('toast-container');
      const toast = document.createElement('div');

      const palette = {
        success: 'bg-[#221007] border-[#fbbf24] text-[#fef3c7]',
        error: 'bg-[#3f0909] border-rose-500 text-rose-100',
        info: 'bg-[#221007] border-[#d4af37]/70 text-[#f6ebd4]',
      };

      const iconMap = {
        success: 'fa-circle-check text-[#fbbf24]',
        error: 'fa-circle-exclamation text-rose-400',
        info: 'fa-circle-info text-[#d4af37]',
      };

      toast.className = `pointer-events-auto flex items-center gap-2.5 px-4 py-3 rounded-xl border shadow-2xl text-sm transition-all duration-200 translate-y-2 opacity-0 ${palette[variant] || palette.info}`;
      toast.innerHTML = `
        <i class="fa-solid ${iconMap[variant] || iconMap.info} shrink-0"></i>
        <span class="leading-snug">${escapeHtml(message)}</span>
      `;

      container.appendChild(toast);
      requestAnimationFrame(() => {
        toast.classList.remove('translate-y-2', 'opacity-0');
      });

      setTimeout(() => {
        toast.classList.add('opacity-0', 'translate-y-2');
        setTimeout(() => toast.remove(), 220);
      }, 2600);
    }

    function openConfirmDialog(title, message, onConfirm) {
      document.getElementById('confirm-modal-title').textContent = title;
      document.getElementById('confirm-modal-message').textContent = message;
      state.pendingConfirmFn = onConfirm;

      const modal = document.getElementById('confirm-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeConfirmDialog() {
      const modal = document.getElementById('confirm-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      state.pendingConfirmFn = null;
    }

    // =========================================================================
    // 5. การจัดการรูปตราสัญลักษณ์ (อัปโหลด / เปลี่ยน / ลบ)
    // =========================================================================
    function renderEmblemImage(dataUrl) {
      const placeholder = document.getElementById('emblem-placeholder');
      const img = document.getElementById('emblem-preview-img');
      const controls = document.getElementById('emblem-controls');

      if (dataUrl) {
        img.src = dataUrl;
        img.classList.remove('hidden');
        placeholder.classList.add('hidden');
        controls.classList.remove('hidden');
        controls.classList.add('flex');
      } else {
        img.src = '';
        img.classList.add('hidden');
        placeholder.classList.remove('hidden');
        controls.classList.add('hidden');
        controls.classList.remove('flex');
      }
    }

    function clearEmblemImage() {
      try {
        localStorage.removeItem(STORAGE_KEYS.emblem);
      } catch (err) {
        console.warn('ลบรูปตราออกจาก localStorage ไม่สำเร็จ:', err);
      }
      renderEmblemImage(null);
      showToast('ลบรูปตราสัญลักษณ์ออกแล้ว สามารถอัปโหลดรูปใหม่ได้', 'info');
    }

    // =========================================================================
    // 6. การจัดการผู้เล่น คะแนน และโหมดแก้ไข/แอดมิน
    // =========================================================================
    function toggleAdminMode() {
      state.isAdminMode = !state.isAdminMode;
      try {
        localStorage.setItem(STORAGE_KEYS.adminMode, String(state.isAdminMode));
      } catch (err) {}

      updateAdminModeButton();
      renderAll();
      showToast(
        state.isAdminMode
          ? 'เปิดโหมดแก้ไข/แอดมิน (สามารถปรับคะแนนและลบรายการได้)'
          : 'ปิดโหมดแก้ไข (หน้าจอสำหรับแสดงผลอย่างเดียว)',
        'info'
      );
    }

    function updateAdminModeButton() {
      const btn = document.getElementById('admin-mode-btn');
      const icon = document.getElementById('admin-mode-icon');
      const label = document.getElementById('admin-mode-label');

      if (state.isAdminMode) {
        btn.className =
          'px-3.5 py-2.5 rounded-xl bg-[#2d160b] hover:bg-[#3c1e0f] border border-[#fbbf24]/70 text-[#fbbf24] text-xs sm:text-sm font-semibold transition flex items-center gap-1.5 cursor-pointer';
        icon.className = 'fa-solid fa-lock-open';
        label.textContent = 'โหมดแก้ไข: เปิด';
      } else {
        btn.className =
          'px-3.5 py-2.5 rounded-xl bg-[#180a05] hover:bg-[#241008] border border-[#d4af37]/30 text-[#e2cfa9]/75 text-xs sm:text-sm font-medium transition flex items-center gap-1.5 cursor-pointer';
        icon.className = 'fa-solid fa-lock';
        label.textContent = 'โหมดแก้ไข: ปิด';
      }
    }

    function openAddPlayerModal() {
      const modal = document.getElementById('add-player-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      setTimeout(() => document.getElementById('player-name-input').focus(), 40);
    }

    function closeAddPlayerModal() {
      const modal = document.getElementById('add-player-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      document.getElementById('add-player-form').reset();
      document.getElementById('player-score-input').value = '0';
    }

    function addPlayer(name, unit, initialScore) {
      const cleanName = String(name || '').trim();
      const cleanUnit = String(unit || '').trim();
      const numericScore = Number.isFinite(Number(initialScore)) ? Math.trunc(Number(initialScore)) : 0;

      if (!cleanName) {
        showToast('กรุณากรอกหมวดหรือหัวข้อแต้ม', 'error');
        return;
      }

      const exists = state.players.some((p) => p.name.toLowerCase() === cleanName.toLowerCase());
      if (exists) {
        showToast(`มีหมวดแต้ม "${cleanName}" อยู่ในกระดานแล้ว`, 'error');
        return;
      }

      state.players.push({
        id: `t_${Date.now()}_${Math.random().toString(36).slice(2, 6)}`,
        name: cleanName,
        unit: cleanUnit,
        score: numericScore,
      });

      savePlayers();
      renderAll();
      closeAddPlayerModal();
      showToast(`เพิ่มหมวดแต้ม "${cleanName}" ลงกระดานเรียบร้อย`, 'success');
    }

    function adjustScore(playerId, delta) {
      if (!state.isAdminMode) {
        showToast('กรุณาเปิด "โหมดแก้ไข" ก่อนปรับคะแนน', 'info');
        return;
      }

      const player = state.players.find((p) => p.id === playerId);
      if (!player) return;

      player.score = Math.trunc(player.score + Number(delta));
      savePlayers();
      renderAll();
    }

    function openCustomScoreModal(playerId) {
      if (!state.isAdminMode) {
        showToast('กรุณาเปิด "โหมดแก้ไข" ก่อนกำหนดคะแนน', 'info');
        return;
      }

      const player = state.players.find((p) => p.id === playerId);
      if (!player) return;

      document.getElementById('custom-score-target').innerHTML =
        `หมวดแต้ม: <strong class="text-[#fbbf24]">${escapeHtml(player.name)}</strong> (แต้มปัจจุบัน: <span class="font-semibold text-[#fef3c7]">${formatArabicNumber(player.score)}</span>)`;

      const input = document.getElementById('custom-score-input');
      input.value = '';

      const modal = document.getElementById('custom-score-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      setTimeout(() => input.focus(), 40);
    }

    function closeCustomScoreModal() {
      const modal = document.getElementById('custom-score-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      state.customScorePlayerId = null;
    }

    function applyCustomScore(mode) {
      if (!state.customScorePlayerId) return;
      const raw = document.getElementById('custom-score-input').value;
      const parsed = parseInt(raw, 10);

      if (Number.isNaN(parsed)) {
        showToast('กรุณากรอกจำนวนแต้มเป็นตัวเลข', 'error');
        return;
      }

      const player = state.players.find((p) => p.id === state.customScorePlayerId);
      if (!player) return;

      if (mode === 'add') {
        player.score += parsed;
        showToast(
          `ปรับแต้ม "${player.name}" (${parsed >= 0 ? '+' : ''}${formatArabicNumber(parsed)}) แล้ว`,
          'success'
        );
      } else {
        player.score = parsed;
        showToast(`ตั้งแต้ม "${player.name}" เป็น ${formatArabicNumber(parsed)} แต้มแล้ว`, 'success');
      }

      savePlayers();
      renderAll();
      closeCustomScoreModal();
    }

    function requestDeletePlayer(playerId) {
      if (!state.isAdminMode) {
        showToast('กรุณาเปิด "โหมดแก้ไข" ก่อนลบรายการ', 'info');
        return;
      }

      const player = state.players.find((p) => p.id === playerId);
      if (!player) return;

      openConfirmDialog(
        'ยืนยันการลบหมวดแต้ม',
        `ต้องการลบหมวดแต้ม "${player.name}" ออกจากกระดานแต้มใช่หรือไม่?`,
        () => {
          state.players = state.players.filter((p) => p.id !== playerId);
          savePlayers();
          renderAll();
          showToast(`ลบหมวดแต้ม "${player.name}" แล้ว`, 'info');
        }
      );
    }

    function confirmResetScores() {
      if (!state.isAdminMode) {
        showToast('กรุณาเปิด "โหมดแก้ไข" ก่อนรีเซ็ตแต้ม', 'info');
        return;
      }

      if (state.players.length === 0) {
        showToast('ยังไม่มีรายการในกระดานแต้ม', 'info');
        return;
      }

      openConfirmDialog(
        'ยืนยันการรีเซ็ตแต้มทั้งหมด',
        'ต้องการรีเซ็ตแต้มของทุกหมวดในกระดานให้กลับเป็น 0 ใช่หรือไม่? (หมวดแต้มยังคงอยู่)',
        () => {
          state.players = state.players.map((p) => ({ ...p, score: 0 }));
          savePlayers();
          renderAll();
          showToast('รีเซ็ตแต้มทั้งหมดเป็น 0 เรียบร้อย', 'info');
        }
      );
    }

    // =========================================================================
    // 7. การเรนเดอร์ส่วนประกอบทั้งหมด (สรุป, แท่น 1-3, กราฟ 1-5, ตาราง)
    // =========================================================================
    function renderAll() {
      enforceLockedHeading();
      updateAdminModeButton();

      const sorted = getSortedPlayers();
      renderStatsSummary(sorted);
      renderPodium(sorted);
      renderTop5Chart(sorted);
      renderLeaderboardTable(sorted);
    }

    function renderStatsSummary(sorted) {
      const totalPlayers = sorted.length;
      const topScore = totalPlayers > 0 ? Math.max(...sorted.map((p) => p.score)) : 0;
      const totalScore = sorted.reduce((sum, p) => sum + p.score, 0);

      document.getElementById('stat-total-players').textContent = formatArabicNumber(totalPlayers);
      document.getElementById('stat-top-score').textContent = formatArabicNumber(topScore);
      document.getElementById('stat-total-score').textContent = formatArabicNumber(totalScore);
    }

    function renderPodium(sorted) {
      const grid = document.getElementById('podium-grid');

      if (sorted.length === 0) {
        grid.innerHTML = `
          <div class="md:col-span-3 bg-[#210f07]/80 border border-dashed border-[#d4af37]/35 rounded-2xl p-8 text-center text-[#e2cfa9]/70">
            ยังไม่มีหมวดแต้มในกระดาน กดปุ่ม "เพิ่มหมวดแต้ม" เพื่อเริ่มต้นบันทึกแต้ม
          </div>
        `;
        return;
      }

      // จัดเรียงหน้าตาแท่นให้ อันดับ 2 อยู่ซ้าย อันดับ 1 อยู่กลางสูงเด่น อันดับ 3 อยู่ขวา (บนจอใหญ่)
      const slots = [
        { rank: 2, player: sorted[1] || null, orderCls: 'order-2 md:order-1', heightCls: 'md:min-h-[210px]' },
        { rank: 1, player: sorted[0] || null, orderCls: 'order-1 md:order-2', heightCls: 'md:min-h-[248px]' },
        { rank: 3, player: sorted[2] || null, orderCls: 'order-3 md:order-3', heightCls: 'md:min-h-[192px]' },
      ];

      const rankTheme = {
        1: {
          badge: 'อันดับ 1 • แต้มสูงสุด',
          badgeStyle: 'bg-gradient-to-r from-[#fbbf24] to-[#d97706] text-[#1c0c04] font-bold',
          cardStyle: 'bg-gradient-to-b from-[#4f0e0e] via-[#2f0d07] to-[#1e0b05] border-2 border-[#fbbf24] shadow-[0_12px_30px_rgba(251,191,36,0.16)]',
          scoreColor: 'text-[#fbbf24]',
          icon: 'fa-crown text-[#fbbf24]',
        },
        2: {
          badge: 'อันดับ 2 • รองแต้มสูงสุด',
          badgeStyle: 'bg-gradient-to-r from-slate-200 to-slate-400 text-[#1c1917] font-bold',
          cardStyle: 'bg-gradient-to-b from-[#2c150b] via-[#221008] to-[#190b05] border border-slate-300/55 shadow-lg',
          scoreColor: 'text-slate-200',
          icon: 'fa-medal text-slate-300',
        },
        3: {
          badge: 'อันดับ 3 • แต้มเด่น',
          badgeStyle: 'bg-gradient-to-r from-amber-500 to-amber-700 text-[#fef3c7] font-bold',
          cardStyle: 'bg-gradient-to-b from-[#2c150b] via-[#221008] to-[#190b05] border border-amber-500/55 shadow-lg',
          scoreColor: 'text-amber-400',
          icon: 'fa-award text-amber-400',
        },
      };

      grid.innerHTML = slots.map((slot) => {
        const theme = rankTheme[slot.rank];

        if (!slot.player) {
          return `
            <div class="${slot.orderCls} ${slot.heightCls} bg-[#1a0b05]/65 border border-dashed border-[#d4af37]/25 rounded-2xl p-5 flex flex-col items-center justify-center text-center text-[#e2cfa9]/45 text-sm">
              <span class="text-xs px-2.5 py-1 rounded-full bg-[#241108] border border-[#d4af37]/20 mb-2">${theme.badge}</span>
              <span>ยังไม่มีหมวดแต้มในลำดับนี้</span>
            </div>
          `;
        }

        const p = slot.player;
        const unitHtml = p.unit
          ? `<p class="text-xs text-[#e2cfa9]/75 mt-1 truncate">${escapeHtml(p.unit)}</p>`
          : `<p class="text-xs text-[#e2cfa9]/40 mt-1">ไม่ระบุรายละเอียดภารกิจ</p>`;

        const quickActionsHtml = state.isAdminMode
          ? `
            <div class="flex flex-wrap items-center justify-center gap-1.5 mt-3">
              <button type="button" onclick="adjustScore('${p.id}', -1)" class="px-2 h-8 rounded-lg bg-[#140804] hover:bg-[#7f1d1d] border border-[#d4af37]/30 text-xs font-bold text-[#e2cfa9] transition cursor-pointer" title="ลด 1 แต้ม">-1</button>
              <button type="button" onclick="adjustScore('${p.id}', 1)" class="px-2 h-8 rounded-lg bg-[#140804] hover:bg-[#92400e] border border-[#d4af37]/40 text-xs font-bold text-[#fbbf24] transition cursor-pointer" title="เพิ่ม 1 แต้ม">+1</button>
              <button type="button" onclick="adjustScore('${p.id}', 5)" class="px-2 h-8 rounded-lg bg-[#7f1d1d] hover:bg-[#991b1b] border border-[#fbbf24]/55 text-xs font-bold text-[#fef3c7] transition cursor-pointer" title="เพิ่ม 5 แต้ม">+5</button>
              <button type="button" onclick="adjustScore('${p.id}', 10)" class="px-2 h-8 rounded-lg bg-[#92400e] hover:bg-[#b45309] border border-[#fbbf24]/65 text-xs font-bold text-[#fef3c7] transition cursor-pointer" title="เพิ่ม 10 แต้ม">+10</button>
            </div>
          `
          : '';

        return `
          <div class="${slot.orderCls} ${slot.heightCls} ${theme.cardStyle} rounded-2xl p-5 flex flex-col justify-between text-center transition-transform duration-200 hover:-translate-y-0.5">
            <div class="flex items-center justify-between gap-2">
              <span class="px-3 py-1 rounded-full text-xs ${theme.badgeStyle}">${theme.badge}</span>
              <i class="fa-solid ${theme.icon} text-lg"></i>
            </div>

            <div class="my-3.5 min-w-0">
              <h3 class="font-royal text-2xl sm:text-[26px] font-bold text-[#fef3c7] truncate" title="${escapeHtml(p.name)}">
                ${escapeHtml(p.name)}
              </h3>
              ${unitHtml}
            </div>

            <div class="pt-3 border-t border-[#d4af37]/20">
              <div class="text-2xl sm:text-3xl font-bold ${theme.scoreColor}">
                ${formatArabicNumber(p.score)} <span class="text-xs font-normal text-[#e2cfa9]/75">แต้ม</span>
              </div>
              ${quickActionsHtml}
            </div>
          </div>
        `;
      }).join('');
    }

    function renderTop5Chart(sorted) {
      const container = document.getElementById('top5-chart-body');
      const maxLabel = document.getElementById('chart-max-label');

      if (sorted.length === 0) {
        maxLabel.textContent = 'แต้มสูงสุด: 0 แต้ม';
        container.innerHTML = `
          <div class="py-8 text-center text-sm text-[#e2cfa9]/60 border border-dashed border-[#d4af37]/25 rounded-xl bg-[#160904]/60">
            ยังไม่มีแต้มสำหรับแสดงในแผนภูมิอันดับ 1 - 5
          </div>
        `;
        return;
      }

      const top5 = sorted.slice(0, 5);
      const maxScore = Math.max(...top5.map((p) => p.score));
      const minScore = Math.min(...top5.map((p) => p.score));
      const span = maxScore - minScore;

      maxLabel.textContent = `แต้มสูงสุด: ${formatArabicNumber(maxScore)} แต้ม`;

      const barPalettes = [
        {
          rankTag: '1',
          rankBadgeStyle: 'bg-gradient-to-br from-[#fbbf24] to-[#b45309] text-[#1c0c04] font-bold',
          barGradient: 'from-[#991b1b] via-[#d97706] to-[#fbbf24]',
          scoreColor: 'text-[#fbbf24]',
          label: 'อันดับ 1',
        },
        {
          rankTag: '2',
          rankBadgeStyle: 'bg-slate-300 text-[#1c1917] font-bold',
          barGradient: 'from-[#475569] via-[#94a3b8] to-[#e2e8f0]',
          scoreColor: 'text-slate-200',
          label: 'อันดับ 2',
        },
        {
          rankTag: '3',
          rankBadgeStyle: 'bg-amber-600 text-[#fef3c7] font-bold',
          barGradient: 'from-[#78350f] via-[#b45309] to-[#f59e0b]',
          scoreColor: 'text-amber-400',
          label: 'อันดับ 3',
        },
        {
          rankTag: '4',
          rankBadgeStyle: 'bg-[#360c0c] border border-[#d4af37]/50 text-[#f6ebd4] font-semibold',
          barGradient: 'from-[#4c0519] via-[#881337] to-[#e11d48]',
          scoreColor: 'text-rose-200',
          label: 'อันดับ 4',
        },
        {
          rankTag: '5',
          rankBadgeStyle: 'bg-[#2c150a] border border-[#d4af37]/40 text-[#e2cfa9] font-semibold',
          barGradient: 'from-[#3b1808] via-[#78350f] to-[#ca8a04]',
          scoreColor: 'text-[#e2cfa9]',
          label: 'อันดับ 5',
        },
      ];

      container.innerHTML = top5.map((player, idx) => {
        const theme = barPalettes[idx];
        let percent = 0;

        if (maxScore <= 0 && minScore <= 0) {
          percent = span === 0 ? 8 : Math.max(8, Math.round(((player.score - minScore) / span) * 100));
        } else if (maxScore === minScore) {
          percent = 100;
        } else {
          percent = Math.max(10, Math.min(100, Math.round((player.score / maxScore) * 100)));
        }

        const unitSuffix = player.unit
          ? `<span class="text-xs text-[#e2cfa9]/65 ml-1.5">• ${escapeHtml(player.unit)}</span>`
          : '';

        return `
          <div>
            <div class="flex items-center justify-between gap-2 mb-1.5">
              <div class="flex items-center gap-2.5 min-w-0">
                <span class="w-7 h-7 rounded-lg text-xs flex items-center justify-center shrink-0 ${theme.rankBadgeStyle}">
                  ${theme.rankTag}
                </span>
                <div class="truncate">
                  <span class="font-semibold text-sm sm:text-base text-[#fef3c7]">${escapeHtml(player.name)}</span>
                  ${unitSuffix}
                </div>
              </div>
              <div class="text-sm sm:text-base font-bold shrink-0 ${theme.scoreColor}">
                ${formatArabicNumber(player.score)} <span class="text-xs font-normal text-[#e2cfa9]/70">แต้ม</span>
              </div>
            </div>

            <div class="w-full h-5 sm:h-6 bg-[#130804] rounded-xl p-0.5 border border-[#d4af37]/25 relative overflow-hidden">
              <!-- เส้นแบ่งสัดส่วน 25%, 50%, 75% -->
              <div class="absolute inset-0 grid grid-cols-4 pointer-events-none">
                <div class="border-r border-[#d4af37]/15"></div>
                <div class="border-r border-[#d4af37]/15"></div>
                <div class="border-r border-[#d4af37]/15"></div>
                <div></div>
              </div>

              <div
                class="chart-bar-fill h-full rounded-[10px] bg-gradient-to-r ${theme.barGradient} flex items-center justify-end pr-2.5 shadow"
                style="width: ${percent}%"
              >
                ${percent >= 22 ? `<span class="text-[11px] font-bold text-[#140804] select-none">${theme.label} (${percent}%)</span>` : ''}
              </div>
            </div>
          </div>
        `;
      }).join('');
    }

    function renderLeaderboardTable(sorted) {
      const tbody = document.getElementById('leaderboard-tbody');
      const countLabel = document.getElementById('table-count-label');
      const actionsHeader = document.getElementById('table-actions-header');

      actionsHeader.classList.toggle('hidden', !state.isAdminMode);

      const query = state.searchQuery.trim().toLowerCase();
      const rows = sorted
        .map((player, index) => ({ ...player, rank: index + 1 }))
        .filter((item) => {
          if (!query) return true;
          return (
            item.name.toLowerCase().includes(query) ||
            (item.unit && item.unit.toLowerCase().includes(query))
          );
        });

      countLabel.textContent = `แสดง ${formatArabicNumber(rows.length)} จาก ${formatArabicNumber(sorted.length)} รายการ`;

      if (rows.length === 0) {
        const emptyText = query
          ? `ไม่พบหมวดแต้มหรือรายละเอียดที่ตรงกับ "${escapeHtml(state.searchQuery)}"`
          : 'ยังไม่มีรายการในกระดานแต้ม';
        tbody.innerHTML = `
          <tr>
            <td colspan="${state.isAdminMode ? 4 : 3}" class="py-10 px-4 text-center text-[#e2cfa9]/65">
              ${emptyText}
            </td>
          </tr>
        `;
        return;
      }

      tbody.innerHTML = rows.map((row) => {
        let rankCell = `
          <span class="inline-flex items-center justify-center w-8 h-8 rounded-lg bg-[#150904] border border-[#d4af37]/30 text-xs font-bold text-[#e2cfa9]">
            ${formatArabicNumber(row.rank)}
          </span>
        `;
        let rowBg = 'hover:bg-[#2a1309]/70';

        if (row.rank === 1) {
          rankCell = `
            <span class="inline-flex items-center justify-center w-8 h-8 rounded-lg bg-gradient-to-br from-[#fbbf24] to-[#b45309] text-xs font-bold text-[#1c0c04] shadow">
              1
            </span>
          `;
          rowBg = 'bg-[#360d0d]/55 hover:bg-[#421010]/70';
        } else if (row.rank === 2) {
          rankCell = `
            <span class="inline-flex items-center justify-center w-8 h-8 rounded-lg bg-slate-300 text-xs font-bold text-[#1c1917]">
              2
            </span>
          `;
        } else if (row.rank === 3) {
          rankCell = `
            <span class="inline-flex items-center justify-center w-8 h-8 rounded-lg bg-amber-600 text-xs font-bold text-[#fef3c7]">
              3
            </span>
          `;
        }

        const unitBadge = row.unit
          ? `<span class="inline-flex items-center gap-1 text-xs text-[#d4af37]/85 mt-0.5"><i class="fa-solid fa-clipboard-list text-[10px]"></i> ${escapeHtml(row.unit)}</span>`
          : '';

        const actionCell = state.isAdminMode
          ? `
            <td class="py-3.5 px-4 sm:px-6 text-right whitespace-nowrap">
              <div class="inline-flex items-center justify-end gap-1">
                <button type="button" onclick="adjustScore('${row.id}', -1)" class="px-2 py-1.5 rounded-lg bg-[#150904] hover:bg-[#7f1d1d] border border-[#d4af37]/30 text-xs font-semibold text-[#e2cfa9] transition cursor-pointer" title="ลด 1 แต้ม">-1</button>
                <button type="button" onclick="adjustScore('${row.id}', 1)" class="px-2 py-1.5 rounded-lg bg-[#150904] hover:bg-[#92400e] border border-[#d4af37]/40 text-xs font-semibold text-[#fbbf24] transition cursor-pointer" title="เพิ่ม 1 แต้ม">+1</button>
                <button type="button" onclick="adjustScore('${row.id}', 5)" class="px-2 py-1.5 rounded-lg bg-[#7f1d1d] hover:bg-[#991b1b] border border-[#fbbf24]/55 text-xs font-semibold text-[#fef3c7] transition cursor-pointer" title="เพิ่ม 5 แต้ม">+5</button>
                <button type="button" onclick="adjustScore('${row.id}', 10)" class="px-2 py-1.5 rounded-lg bg-[#92400e] hover:bg-[#b45309] border border-[#fbbf24]/65 text-xs font-semibold text-[#fef3c7] transition cursor-pointer" title="เพิ่ม 10 แต้ม">+10</button>
                <button type="button" onclick="openCustomScoreModal('${row.id}')" class="w-8 h-8 rounded-lg bg-[#150904] hover:bg-[#381a0c] border border-[#d4af37]/35 text-xs text-[#fbbf24] transition inline-flex items-center justify-center cursor-pointer" title="ปรับแต้มเอง">
                  <i class="fa-solid fa-pen"></i>
                </button>
                <button type="button" onclick="requestDeletePlayer('${row.id}')" class="w-8 h-8 rounded-lg bg-[#150904] hover:bg-rose-950 border border-rose-500/25 text-xs text-rose-400 hover:text-rose-300 transition inline-flex items-center justify-center cursor-pointer" title="ลบรายการ">
                  <i class="fa-solid fa-trash-can"></i>
                </button>
              </div>
            </td>
          `
          : '';

        return `
          <tr class="${rowBg} transition">
            <td class="py-3.5 px-4 sm:px-6 text-center">${rankCell}</td>
            <td class="py-3.5 px-4">
              <div class="font-semibold text-sm sm:text-base text-[#fef3c7]">${escapeHtml(row.name)}</div>
              ${unitBadge}
            </td>
            <td class="py-3.5 px-4 text-right whitespace-nowrap">
              <span class="text-base sm:text-lg font-bold text-[#fbbf24]">${formatArabicNumber(row.score)}</span>
              <span class="text-xs text-[#e2cfa9]/65 ml-1">แต้ม</span>
            </td>
            ${actionCell}
          </tr>
        `;
      }).join('');
    }

    // =========================================================================
    // 8. คัดลอกสรุปประกาศอันดับ และค้นหา
    // =========================================================================
    function copySummaryAnnouncement() {
      const sorted = getSortedPlayers();
      if (sorted.length === 0) {
        showToast('ยังไม่มีข้อมูลในกระดานแต้มให้คัดลอก', 'error');
        return;
      }

      const subtitle = document.getElementById('subtitle-input').value.trim() || DEFAULT_SUBTITLE;
      const topLabels = ['[อันดับ 1]', '[อันดับ 2]', '[อันดับ 3]'];

      const lines = sorted.map((p, idx) => {
        const prefix = idx < 3 ? topLabels[idx] : `อันดับที่ ${formatArabicNumber(idx + 1)}`;
        const unitText = p.unit ? ` (${p.unit})` : '';
        return `${prefix} ${p.name}${unitText} - ${formatArabicNumber(p.score)} แต้ม`;
      });

      const summaryText =
        `สรุปกระดานแต้ม - ${LOCKED_ORG_NAME}\n` +
        `${subtitle}\n` +
        `----------------------------------------\n` +
        lines.join('\n') +
        `\n----------------------------------------\n` +
        `พัฒนาโดย ออกญา กฤติชาวารีพิพิธอัครธรรมจักร`;

      const helper = document.getElementById('clipboard-box');
      helper.value = summaryText;
      helper.select();
      helper.setSelectionRange(0, 999999);

      try {
        document.execCommand('copy');
        showToast('คัดลอกสรุปกระดานแต้มลงคลิปบอร์ดแล้ว', 'success');
      } catch (err) {
        showToast('ไม่สามารถคัดลอกข้อความได้ในเบราว์เซอร์นี้', 'error');
      }

      window.getSelection().removeAllRanges();
    }

    function clearSearch() {
      state.searchQuery = '';
      document.getElementById('search-input').value = '';
      document.getElementById('clear-search-btn').classList.add('hidden');
      renderAll();
    }

    // =========================================================================
    // 9. ผูก Event Listeners และเริ่มต้นทำงาน
    // =========================================================================
    function bindEvents() {
      // ฟอร์มเพิ่มหมวดแต้มใหม่
      document.getElementById('add-player-form').addEventListener('submit', (e) => {
        e.preventDefault();
        const nameVal = document.getElementById('player-name-input').value;
        const unitVal = document.getElementById('player-unit-input').value;
        const scoreVal = document.getElementById('player-score-input').value;
        addPlayer(nameVal, unitVal, scoreVal);
      });

      // ช่องค้นหา
      document.getElementById('search-input').addEventListener('input', (e) => {
        state.searchQuery = e.target.value;
        document.getElementById('clear-search-btn').classList.toggle('hidden', !state.searchQuery.trim());
        renderLeaderboardTable(getSortedPlayers());
      });

      // บันทึกคำโปรยรองอัตโนมัติ
      const subtitleInput = document.getElementById('subtitle-input');
      subtitleInput.addEventListener('input', (e) => {
        try {
          localStorage.setItem(STORAGE_KEYS.subtitle, e.target.value);
        } catch (err) {}
      });
      subtitleInput.addEventListener('blur', (e) => {
        if (!e.target.value.trim()) {
          e.target.value = DEFAULT_SUBTITLE;
          try {
            localStorage.setItem(STORAGE_KEYS.subtitle, DEFAULT_SUBTITLE);
          } catch (err) {}
        }
      });

      // อัปโหลดรูปตราสัญลักษณ์
      document.getElementById('emblem-file-input').addEventListener('change', (e) => {
        const file = e.target.files && e.target.files[0];
        if (!file) return;

        if (!file.type.startsWith('image/')) {
          showToast('กรุณาเลือกไฟล์รูปภาพเท่านั้น', 'error');
          e.target.value = '';
          return;
        }

        const reader = new FileReader();
        reader.onload = (evt) => {
          const dataUrl = evt.target && evt.target.result;
          if (!dataUrl) return;
          renderEmblemImage(dataUrl);
          try {
            localStorage.setItem(STORAGE_KEYS.emblem, dataUrl);
            showToast('อัปโหลดและบันทึกรูปตราสัญลักษณ์เรียบร้อย', 'success');
          } catch (err) {
            showToast('แสดงรูปภาพแล้ว (ขนาดไฟล์ใหญ่เกินกว่าจะเก็บถาวร)', 'info');
          }
        };
        reader.readAsDataURL(file);
        e.target.value = '';
      });

      // ปุ่มยืนยัน / ยกเลิกใน Modal
      document.getElementById('confirm-cancel-btn').addEventListener('click', closeConfirmDialog);
      document.getElementById('confirm-ok-btn').addEventListener('click', () => {
        if (typeof state.pendingConfirmFn === 'function') {
          state.pendingConfirmFn();
        }
        closeConfirmDialog();
      });

      // กด Enter ใน Modal กำหนดคะแนนเอง
      document.getElementById('custom-score-input').addEventListener('keydown', (e) => {
        if (e.key === 'Enter') {
          e.preventDefault();
          applyCustomScore('add');
        }
      });

      // กด Escape เพื่อปิด Modal ที่เปิดอยู่
      document.addEventListener('keydown', (e) => {
        if (e.key === 'Escape') {
          closeConfirmDialog();
          closeAddPlayerModal();
          closeCustomScoreModal();
        }
      });

      // ป้องกันการแก้ไขหรือลบชื่อหลัก 'กรมพระนาวิกโยธิน'
      const headingEl = document.getElementById('locked-org-title');
      if (headingEl && typeof MutationObserver !== 'undefined') {
        const observer = new MutationObserver(() => enforceLockedHeading());
        observer.observe(headingEl, { characterData: true, childList: true, subtree: true });
      }
    }

    window.addEventListener('DOMContentLoaded', () => {
      loadSavedState();
      bindEvents();
      renderAll();
    });
  </script>
</body>
</html>
