---
layout: home
title: Ödev Teslim Sistemi
---

<style>
  .odev-karti {
    background: #ffffff;
    border: 1px solid #e1e4e8;
    border-radius: 12px;
    padding: 30px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
    max-width: 600px;
    margin: 20px auto;
  }
  .form-grup {
    margin-bottom: 18px;
  }
  .form-grup label {
    display: block;
    font-weight: 600;
    margin-bottom: 6px;
    color: #24292e;
  }
  .form-kontrol {
    width: 100%;
    padding: 10px 12px;
    border: 1px solid #d1d5da;
    border-radius: 6px;
    font-size: 15px;
    box-sizing: border-box;
  }
  .form-kontrol:focus {
    border-color: #0366d6;
    outline: none;
    box-shadow: 0 0 0 3px rgba(3, 102, 214, 0.15);
  }
  .gonder-btn {
    width: 100%;
    background-color: #2ea44f;
    color: white;
    border: none;
    padding: 14px;
    font-size: 16px;
    font-weight: 600;
    border-radius: 6px;
    cursor: pointer;
  }
  .gonder-btn:hover {
    background-color: #2c974b;
  }
</style>

<div class="odev-karti">
  <p style="color: #586069; margin-bottom: 24px;">
    Lütfen aşağıdaki bilgileri eksiksiz doldurarak ödev dosyanızı yükleyiniz.
  </p>

  <form id="odevFormu" method="POST" enctype="multipart/form-data">
    <input type="hidden" name="_subject" value="Yeni Öğrenci Ödevi Teslimi">
    <input type="hidden" name="_captcha" value="false">

    <div class="form-grup">
      <label>Adınız Soyadınız</label>
      <input type="text" name="Ogrenci_Adi" class="form-kontrol" placeholder="Örn: Ahmet Yılmaz" required>
    </div>

    <div class="form-grup">
      <label>Öğrenci Numaranız</label>
      <input type="text" name="Ogrenci_No" class="form-kontrol" placeholder="Örn: 202612345" required>
    </div>

    <div class="form-grup">
      <label>Ödev Dosyası (PDF, ZIP, DOCX - Maks 5MB)</label>
      <input type="file" name="attachment" class="form-kontrol" accept=".pdf,.zip,.rar,.doc,.docx" required>
    </div>

    <div class="form-grup">
      <label>Ek Açıklama veya Proje Linki (İsteğe Bağlı)</label>
      <textarea name="Not" rows="3" class="form-kontrol" placeholder="Varsa belirtmek istediğiniz notlar..."></textarea>
    </div>

    <button type="submit" class="gonder-btn">Ödevi Gönder</button>
  </form>
</div>

<script>
  document.addEventListener("DOMContentLoaded", function() {
    var protokol = "https://";
    var site = "formsubmit.co/";
    var kullanici = "masalturkay77";
    var domain = "gmail.com";
    document.getElementById("odevFormu").action = protokol + site + kullanici + "@" + domain;
  });
</script>
