<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Menu Bundar Dinamis</title>
  <style>
    /* Variabel CSS untuk kemudahan edit */
    :root {
      --main-bg: #191825;
      --accent-color: #52e265;
      --button-size: 80px;
      --icon-size: 60px;
      --radius: 100px; /* Jari-jari penyebaran ikon */
    }

    body {
      margin: 0;
      background: var(--main-bg);
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .circle-menu {
      position: relative;
      width: 300px;
      height: 300px;
    }

    .center-button {
      width: var(--button-size);
      height: var(--button-size);
      background: var(--main-bg);
      color: white;
      border-radius: 50%;
      font-size: 2rem;
      border: 3px solid white;
      cursor: pointer;
      z-index: 100;
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      transition: transform 0.3s ease, background 0.3s ease;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .center-button.active {
      transform: translate(-50%, -50%) rotate(45deg);
      background: var(--accent-color);
      border-color: var(--accent-color);
      color: var(--main-bg);
    }
    
    .menu-icon {
      width: var(--icon-size);
      height: var(--icon-size);
      background: #fff;
      border-radius: 50%;
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      display: flex;
      justify-content: center;
      align-items: center;
      box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
      transition: transform 0.3s cubic-bezier(0.68, -0.55, 0.265, 1.55), opacity 0.3s ease;
      cursor: pointer;
      opacity: 0;
      z-index: 50;
    }

    .menu-icon.active {
      opacity: 1;
    }

    .menu-icon svg {
        width: 30px;
        height: 30px;
        fill: #333;
    }
    
    /* Tombol Edit/Simpan yang akan muncul */
    #editButton {
        position: absolute;
        bottom: 20px;
        right: 20px;
        padding: 10px 20px;
        background: #3498db;
        color: white;
        border: none;
        border-radius: 5px;
        cursor: pointer;
        z-index: 200;
        font-weight: bold;
    }
    
    /* Area Input Edit (tersembunyi secara default) */
    #editArea {
        position: absolute;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        width: 80%;
        max-width: 400px;
        background: white;
        padding: 20px;
        border-radius: 10px;
        box-shadow: 0 10px 20px rgba(0, 0, 0, 0.5);
        z-index: 150;
        display: none;
        flex-direction: column;
        gap: 10px;
    }

    #editArea textarea {
        width: 100%;
        height: 150px;
        padding: 10px;
        border-radius: 5px;
        border: 1px solid #ccc;
        font-family: monospace;
    }

    #saveChanges {
        padding: 10px;
        background: var(--accent-color);
        color: var(--main-bg);
        border: none;
        border-radius: 5px;
        cursor: pointer;
        font-weight: bold;
    }

    /* Input kamera tersembunyi */
    input[type="file"] {
      display: none;
    }
  </style>
</head>
<body>
  <div class="circle-menu" id="circleMenuContainer">
    <button class="center-button" id="centerButton" onclick="toggleMenu()">+</button> 
    </div>

  <div id="editArea">
      <h2>Edit Menu Data (JSON)</h2>
      <textarea id="menuDataInput"></textarea>
      <button id="saveChanges" onclick="saveMenuData()">Simpan Perubahan</button>
  </div>
  
  <button id="editButton" onclick="toggleEditMode()">Edit Menu</button>

  <input type="file" id="cameraInput" accept="image/*" capture="environment" />

  <script>
    let menuOpen = false;
    let editMode = false;
    
    // 💡 Data menu utama yang dapat Anda ubah
    let menuItems = [
      {
        name: "Kamera",
        angle: 270,
        action: "openCamera()",
        svg: '<svg viewBox="0 0 24 24"><path d="M12 15a3 3 0 1 0 0-6 3 3 0 0 0 0 6z"/><path d="M22 6h-3.17L17 4H7L5.17 6H2c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h20c1.1 0 2-.9 2-2V8c0-1.1-.9-2-2-2zm-10 12c-3.31 0-6-2.69-6-6s2.69-6 6-6 6 2.69 6 6-2.69 6-6 6z"/></svg>'
      },
      {
        name: "WhatsApp",
        angle: 315,
        action: "window.location.href='whatsapp://send?text=Halo';",
        svg: '<svg viewBox="0 0 24 24"><path fill="#25D366" d="M12 2C6.48 2 2 6.48 2 12c0 3.12 1.34 5.94 3.48 7.82l-1.4 3.98 4.1-1.35C10.02 21.66 11.98 22 14 22c5.52 0 10-4.48 10-10C24 6.48 19.52 2 12 2zm3.3 14.8c-.28.28-.68.42-1.08.42-.4 0-.8-.14-1.08-.42l-2.42-2.42-2.42 2.42c-.28.28-.68.42-1.08.42-.4 0-.8-.14-1.08-.42l-1.4-1.4c-.28-.28-.42-.68-.42-1.08 0-.4.14-.8.42-1.08l2.42-2.42-2.42-2.42c-.28-.28-.42-.68-.42-1.08 0-.4.14-.8.42-1.08l1.4-1.4c.28-.28.68-.42 1.08-.42.4 0 .8.14 1.08.42l2.42 2.42 2.42-2.42c.28-.28.68-.42 1.08-.42.4 0 .8.14 1.08.42l1.4 1.4c.28.28.42.68.42 1.08 0 .4-.14.8-.42 1.08l-2.42 2.42 2.42 2.42c.28.28.42.68.42 1.08 0 .4-.14.8-.42 1.08l-1.4 1.4z"/></svg>'
      },
      {
        name: "Telegram",
        angle: 0,
        action: "window.location.href='tg://resolve?domain=username_anda';",
        svg: '<svg viewBox="0 0 24 24"><path fill="#229ED9" d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm4.3 8.3L9.6 14.8c-.25.17-.58.17-.83 0L7 13.5l1.5-1.5 5.2-3.8c.2-.14.4-.04.4.2V11c0 .28-.22.5-.5.5h-5c-.28 0-.5-.22-.5-.5s.22-.5.5-.5h4v-1h-4c-1.38 0-2.5 1.12-2.5 2.5s1.12 2.5 2.5 2.5h5c.28 0 .5-.22.5-.5s-.22-.5-.5-.5h-4v-1h4c1.38 0 2.5-1.12 2.5-2.5s-1.12-2.5-2.5-2.5z"/></svg>'
      },
      {
        name: "YouTube",
        angle: 90,
        action: "window.location.href='youtube://www.youtube.com';",
        svg: '<svg viewBox="0 0 24 24"><path fill="#FF0000" d="M10 15.5l6-3.5-6-3.5v7z"/><path d="M21.5 6.5C21.75 6 22 5.5 22 5c0-1.1-.9-2-2-2H4c-1.1 0-2 .9-2 2 0 .5.25 1 .5 1.5L2 19c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2L21.5 6.5zM10 15.5l6-3.5-6-3.5v7z"/></svg>'
      },
      {
        name: "Maps",
        angle: 180,
        action: "window.location.href='geo:0,0?q=Jakarta';",
        svg: '<svg viewBox="0 0 24 24"><path fill="#4285F4" d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z"/></svg>'
      }
    ];

    /**
     * Fungsi untuk membuat elemen ikon menu berdasarkan data
     */
    function renderMenu() {
      const container = document.getElementById('circleMenuContainer');
      // Hapus semua ikon menu lama (kecuali tombol tengah)
      container.querySelectorAll('.menu-icon').forEach(icon => icon.remove());
      
      menuItems.forEach(item => {
        const iconDiv = document.createElement('div');
        iconDiv.className = 'menu-icon';
        iconDiv.setAttribute('data-angle', item.angle);
        iconDiv.setAttribute('onclick', item.action);
        iconDiv.innerHTML = item.svg;
        // Gunakan title untuk tooltip
        iconDiv.setAttribute('title', item.name); 
        
        container.appendChild(iconDiv);
      });
      // Pastikan menu ditutup setelah render
      menuOpen = true; 
      toggleMenu();
    }

    /**
     * Fungsi inti untuk membuka/menutup menu bundar
     */
    function toggleMenu() {
      const icons = document.querySelectorAll('.menu-icon');
      const centerButton = document.getElementById('centerButton');
      const radius = parseFloat(getComputedStyle(document.documentElement).getPropertyValue('--radius'));
      
      centerButton.classList.toggle('active');

      icons.forEach((icon, index) => {
        const angle = parseFloat(icon.dataset.angle);
        const radian = angle * Math.PI / 180;
        
        const x = radius * Math.cos(radian);
        const y = radius * Math.sin(radian);

        if (menuOpen) {
          // TUTUP MENU: kembali ke tengah
          icon.style.transform = 'translate(-50%, -50%)';
          icon.classList.remove('active');
          icon.style.transitionDelay = '0s';
        } else {
          // BUKA MENU: menyebar ke posisi melingkar
          icon.style.transitionDelay = `${index * 0.05}s`;
          icon.style.transform = `translate(-50%, -50%) translate(${x}px, ${y}px)`;
          icon.classList.add('active');
        }
      });

      menuOpen = !menuOpen;
    }

    /**
     * Fungsi untuk menampilkan/menyembunyikan area edit
     */
    function toggleEditMode() {
        const editArea = document.getElementById('editArea');
        const editButton = document.getElementById('editButton');
        editMode = !editMode;

        if (editMode) {
            // Sembunyikan menu bundar
            if (menuOpen) toggleMenu(); 
            document.getElementById('centerButton').style.display = 'none';
            document.querySelectorAll('.menu-icon').forEach(icon => icon.style.display = 'none');

            // Tampilkan area edit
            editArea.style.display = 'flex';
            editButton.textContent = 'Mode Normal';
            // Isi textarea dengan data menu saat ini dalam format JSON
            document.getElementById('menuDataInput').value = JSON.stringify(menuItems, null, 2);
        } else {
            // Mode normal
            editArea.style.display = 'none';
            editButton.textContent = 'Edit Menu';
            document.getElementById('centerButton').style.display = 'flex';
            document.querySelectorAll('.menu-icon').forEach(icon => icon.style.display = 'flex');
        }
    }

    /**
     * Fungsi untuk menyimpan data menu yang diubah dari textarea
     */
    function saveMenuData() {
        const input = document.getElementById('menuDataInput').value;
        try {
            const newData = JSON.parse(input);
            // Validasi sederhana: pastikan newData adalah array
            if (Array.isArray(newData)) {
                menuItems = newData;
                alert('Data menu berhasil diperbarui!');
                renderMenu(); // Render menu baru
                toggleEditMode(); // Kembali ke mode normal
            } else {
                alert('Error: Data harus dalam format Array JSON. Contoh: [ {name: "Nama", angle: 90, ...} ]');
            }
        } catch (e) {
            alert('Error saat memproses JSON: ' + e.message);
        }
    }

    // Fungsi kamera lama
    function openCamera() {
      document.getElementById("cameraInput").click();
      if (menuOpen) {
        toggleMenu(); 
      }
    }

    // Panggil renderMenu saat halaman dimuat
    document.addEventListener('DOMContentLoaded', renderMenu);
  </script>
</body>
</html>
