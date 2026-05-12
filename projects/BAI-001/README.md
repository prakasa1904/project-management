# BAI-001 - OK Car Lombok Transport

This project is the first B-AI development sample.

## Goal

Generate and publish a Lombok transport landing page inspired by:

https://www.okcarlomboktransport.com/

## Local Preview

<!doctype html>
<html lang="id">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>OK Car Lombok Transport | B-AI Preview</title>
    <meta
      name="description"
      content="Preview project BAI-001 for Lombok car rental, Gili shuttle, speedboat, and tour package bookings."
    />
    <style>
      :root {
        color-scheme: light;
        --ink: #17212b;
        --muted: #596677;
        --line: #dce5ea;
        --brand: #0f8a7a;
        --brand-dark: #086257;
        --gold: #f4b63f;
        --paper: #fbfcf7;
        --sky: #dff4f4;
      }

      * {
        box-sizing: border-box;
      }

      body {
        margin: 0;
        font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
        color: var(--ink);
        background: var(--paper);
      }

      a {
        color: inherit;
        text-decoration: none;
      }

      .shell {
        width: min(1120px, calc(100% - 32px));
        margin: 0 auto;
      }

      .nav {
        position: sticky;
        top: 0;
        z-index: 10;
        border-bottom: 1px solid rgba(23, 33, 43, 0.1);
        background: rgba(251, 252, 247, 0.92);
        backdrop-filter: blur(14px);
      }

      .nav-inner {
        display: flex;
        align-items: center;
        justify-content: space-between;
        min-height: 72px;
        gap: 20px;
      }

      .brand {
        display: flex;
        align-items: center;
        gap: 12px;
        font-weight: 800;
      }

      .brand-mark {
        display: grid;
        place-items: center;
        width: 42px;
        height: 42px;
        border-radius: 8px;
        color: white;
        background: linear-gradient(135deg, var(--brand), #14b8a6);
      }

      .nav-links {
        display: flex;
        align-items: center;
        gap: 18px;
        color: var(--muted);
        font-size: 14px;
        font-weight: 650;
      }

      .button {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        gap: 8px;
        min-height: 42px;
        padding: 0 16px;
        border-radius: 8px;
        border: 1px solid transparent;
        font-weight: 750;
      }

      .button.primary {
        color: white;
        background: var(--brand);
      }

      .button.secondary {
        color: var(--brand-dark);
        border-color: rgba(15, 138, 122, 0.24);
        background: white;
      }

      .hero {
        padding: 54px 0 44px;
        background:
          linear-gradient(105deg, rgba(8, 98, 87, 0.9), rgba(15, 138, 122, 0.45)),
          url("https://images.unsplash.com/photo-1537956965359-7573183d1f57?auto=format&fit=crop&w=1800&q=80");
        background-size: cover;
        background-position: center;
        color: white;
      }

      .hero-grid {
        display: grid;
        grid-template-columns: minmax(0, 1fr) 360px;
        align-items: end;
        gap: 32px;
      }

      .eyebrow {
        display: inline-flex;
        padding: 7px 10px;
        border: 1px solid rgba(255, 255, 255, 0.3);
        border-radius: 999px;
        font-size: 13px;
        font-weight: 750;
        background: rgba(255, 255, 255, 0.14);
      }

      h1 {
        max-width: 760px;
        margin: 18px 0 16px;
        font-size: clamp(40px, 7vw, 76px);
        line-height: 0.95;
        letter-spacing: 0;
      }

      .hero-copy {
        max-width: 660px;
        margin: 0 0 24px;
        color: rgba(255, 255, 255, 0.88);
        font-size: 18px;
        line-height: 1.6;
      }

      .hero-actions {
        display: flex;
        flex-wrap: wrap;
        gap: 12px;
      }

      .booking-panel {
        border-radius: 8px;
        padding: 20px;
        color: var(--ink);
        background: rgba(255, 255, 255, 0.94);
        box-shadow: 0 24px 80px rgba(0, 0, 0, 0.22);
      }

      .booking-panel h2 {
        margin: 0 0 12px;
        font-size: 20px;
      }

      .booking-panel label {
        display: block;
        margin-top: 10px;
        color: var(--muted);
        font-size: 12px;
        font-weight: 750;
      }

      .booking-panel input,
      .booking-panel textarea {
        width: 100%;
        margin-top: 6px;
        border: 1px solid var(--line);
        border-radius: 8px;
        padding: 10px 11px;
        font: inherit;
      }

      .booking-panel textarea {
        min-height: 82px;
        resize: vertical;
      }

      section {
        padding: 54px 0;
      }

      .section-head {
        display: flex;
        justify-content: space-between;
        align-items: end;
        gap: 24px;
        margin-bottom: 24px;
      }

      .section-head h2 {
        margin: 0;
        font-size: clamp(28px, 4vw, 44px);
      }

      .section-head p {
        max-width: 480px;
        margin: 0;
        color: var(--muted);
        line-height: 1.6;
      }

      .cards {
        display: grid;
        grid-template-columns: repeat(3, minmax(0, 1fr));
        gap: 18px;
      }

      .card {
        overflow: hidden;
        border: 1px solid var(--line);
        border-radius: 8px;
        background: white;
      }

      .card-media {
        min-height: 150px;
        background:
          linear-gradient(135deg, rgba(15, 138, 122, 0.82), rgba(244, 182, 63, 0.6)),
          var(--image);
        background-size: cover;
        background-position: center;
      }

      .card-body {
        padding: 18px;
      }

      .card h3 {
        margin: 0 0 8px;
        font-size: 20px;
      }

      .card p,
      .card li {
        color: var(--muted);
        line-height: 1.55;
      }

      .card ul {
        padding-left: 18px;
        margin: 12px 0 16px;
      }

      .band {
        color: white;
        background: var(--brand-dark);
      }

      .band-grid {
        display: grid;
        grid-template-columns: 1fr 1fr 1fr;
        gap: 18px;
      }

      .metric {
        border: 1px solid rgba(255, 255, 255, 0.18);
        border-radius: 8px;
        padding: 18px;
      }

      .metric strong {
        display: block;
        margin-bottom: 6px;
        font-size: 30px;
      }

      .footer {
        padding: 36px 0;
        border-top: 1px solid var(--line);
        background: white;
      }

      .footer-grid {
        display: flex;
        justify-content: space-between;
        gap: 24px;
        color: var(--muted);
      }

      @media (max-width: 860px) {
        .nav-links {
          display: none;
        }

        .hero-grid,
        .cards,
        .band-grid {
          grid-template-columns: 1fr;
        }

        .section-head {
          align-items: start;
          flex-direction: column;
        }
      }
    </style>
  </head>
  <body>
    <nav class="nav">
      <div class="shell nav-inner">
        <a class="brand" href="/">
          <span class="brand-mark">OK</span>
          <span>OK Car Lombok</span>
        </a>
        <div class="nav-links">
          <a href="#tarif">Tarif</a>
          <a href="#wisata">Paket Wisata</a>
          <a href="#booking">Booking</a>
          <a href="#kontak">Hubungi Kami</a>
        </div>
        <a class="button primary" href="https://wa.me/6281338880010">Pesan</a>
      </div>
    </nav>

    <header class="hero">
      <div class="shell hero-grid">
        <div>
          <span class="eyebrow">Sewa mobil, shuttle Gili, speedboat, dan paket wisata Lombok</span>
          <h1>Sewa Mobil di Lombok Tanpa Ribet</h1>
          <p class="hero-copy">
            Kendaraan bersih, driver lokal berpengalaman, dan layanan jemput bandara menuju Gili Trawangan mulai dari Rp 125.000.
          </p>
          <div class="hero-actions">
            <a class="button primary" href="https://wa.me/6281338880010">Booking WhatsApp</a>
            <a class="button secondary" href="#tarif">Lihat Tarif</a>
          </div>
        </div>

        <form id="booking" class="booking-panel">
          <h2>Pesan Sekarang</h2>
          <label>Nama</label>
          <input placeholder="Nama lengkap" />
          <label>Nomor WhatsApp</label>
          <input placeholder="+62..." />
          <label>Rencana perjalanan</label>
          <textarea placeholder="Bandara ke Senggigi, 3 orang, 12 Juni"></textarea>
          <button class="button primary" type="button" style="width: 100%; margin-top: 14px">Kirim Permintaan</button>
        </form>
      </div>
    </header>

    <main>
      <section id="tarif">
        <div class="shell">
          <div class="section-head">
            <h2>Pilihan Kendaraan</h2>
            <p>Harga dibuat mudah dipindai untuk wisatawan: lepas kunci, dengan driver, atau paket lengkap driver dan BBM.</p>
          </div>
          <div class="cards">
            <article class="card">
              <div class="card-media" style="--image: url('https://images.unsplash.com/photo-1549924231-f129b911e442?auto=format&fit=crop&w=900&q=80')"></div>
              <div class="card-body">
                <h3>AGYA / BRIO</h3>
                <p>City car hemat untuk pasangan dan keluarga kecil.</p>
                <ul>
                  <li>Lepas kunci 12 jam: Rp 225.000</li>
                  <li>Lepas kunci 24 jam: Rp 275.000</li>
                  <li>Driver + BBM 12 jam: Rp 600.000</li>
                </ul>
                <a class="button secondary" href="https://wa.me/6281338880010">Pesan</a>
              </div>
            </article>

            <article class="card">
              <div class="card-media" style="--image: url('https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=900&q=80')"></div>
              <div class="card-body">
                <h3>AVANZA / XPANDER</h3>
                <p>Mobil keluarga nyaman untuk keliling Mataram, Senggigi, Kuta Mandalika, dan pelabuhan.</p>
                <ul>
                  <li>Lepas kunci 12 jam: Rp 300.000</li>
                  <li>Lepas kunci 24 jam: Rp 350.000</li>
                  <li>Driver + BBM 12 jam: Rp 700.000</li>
                </ul>
                <a class="button secondary" href="https://wa.me/6281338880010">Pesan</a>
              </div>
            </article>

            <article class="card">
              <div class="card-media" style="--image: url('https://images.unsplash.com/photo-1600320254374-ce2d293c324e?auto=format&fit=crop&w=900&q=80')"></div>
              <div class="card-body">
                <h3>HIACE / PREMIO</h3>
                <p>Armada grup untuk rombongan wisata, kantor, dan perjalanan keluarga besar.</p>
                <ul>
                  <li>Driver 12 jam: Rp 800.000</li>
                  <li>Driver + BBM 12 jam: Rp 1.000.000</li>
                  <li>Premio tersedia untuk premium group</li>
                </ul>
                <a class="button secondary" href="https://wa.me/6281338880010">Pesan</a>
              </div>
            </article>
          </div>
        </div>
      </section>

      <section id="wisata" class="band">
        <div class="shell">
          <div class="section-head">
            <h2>Paket Populer</h2>
            <p style="color: rgba(255,255,255,0.76)">Transport, speedboat, dan itinerary bisa digabung dalam satu pemesanan.</p>
          </div>
          <div class="band-grid">
            <div class="metric"><strong>Rp 125k</strong>Bandara ke Gili Trawangan sharing shuttle</div>
            <div class="metric"><strong>Rp 350k</strong>Speedboat private Teluk Nara ke Gili</div>
            <div class="metric"><strong>10+ tahun</strong>Pengalaman transport wisata Lombok</div>
          </div>
        </div>
      </section>
    </main>

    <footer id="kontak" class="footer">
      <div class="shell footer-grid">
        <div>
          <strong>OK Car Lombok Transport</strong>
          <p>Preview generated by B-AI project BAI-001.</p>
        </div>
        <div>
          <a href="https://www.okcarlomboktransport.com/">Target design reference</a>
        </div>
      </div>
    </footer>
  </body>
</html>

For browser access, configure wildcard local DNS for:



## Published Artifact


