<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Nexora — Identificación Médica QR</title>
  <!-- Librería ligera para generar códigos QR en el navegador -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js" defer></script>
  <style>
    :root {
      --bg: #f4f7fa;
      --card: #ffffff;
      --text: #16202a;
      --muted: #5a6978;
      --primary: #0f6cbd;
      --primary-dark: #0a4d8c;
      --danger: #c62828;
      --danger-bg: #fdecea;
      --warning-bg: #fff8e1;
      --warning-border: #f59e0b;
      --border: #dce3ec;
      --radius: 14px;
      --shadow: 0 8px 24px rgba(15, 23, 42, 0.06);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
      padding: 16px;
    }

    .container {
      max-width: 880px;
      margin: 0 auto;
    }

    header {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 20px 24px;
      box-shadow: var(--shadow);
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 16px;
      margin-bottom: 16px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-badge {
      width: 44px;
      height: 44px;
      border-radius: 12px;
      background: var(--danger);
      color: #fff;
      display: grid;
      place-items: center;
      font-weight: 800;
      font-size: 1.25rem;
    }

    .brand h1 {
      font-size: 1.35rem;
      line-height: 1.2;
    }

    .brand p {
      font-size: 0.88rem;
      color: var(--muted);
    }

    .tabs {
      display: flex;
      gap: 8px;
    }

    .tab-btn {
      border: 1px solid var(--border);
      background: #fff;
      color: var(--text);
      padding: 10px 16px;
      border-radius: 10px;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .tab-btn.active {
      background: var(--primary);
      color: #fff;
      border-color: var(--primary);
    }

    .disclaimer {
      background: var(--warning-bg);
      border-left: 4px solid var(--warning-border);
      padding: 12px 16px;
      border-radius: 10px;
      font-size: 0.88rem;
      color: #4b3800;
      margin-bottom: 18px;
    }

    .panel {
      display: none;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 24px;
      box-shadow: var(--shadow);
      margin-bottom: 20px;
    }

    .panel.active {
      display: block;
    }

    .emergency-header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: flex-start;
      gap: 12px;
      border-bottom: 2px solid var(--danger-bg);
      padding-bottom: 16px;
      margin-bottom: 20px;
    }

    .person-name {
      font-size: 1.6rem;
      font-weight: 800;
    }

    .meta-line {
      color: var(--muted);
      font-size: 0.95rem;
    }

    .blood-pill {
      background: var(--danger-bg);
      color: var(--danger);
      border: 1px solid #f5c2c7;
      padding: 8px 14px;
      border-radius: 999px;
      font-weight: 800;
      font-size: 1rem;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 16px;
      margin-bottom: 20px;
    }

    .info-box {
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 16px;
      background: #fafbfd;
    }

    .info-box.alert-box {
      background: var(--danger-bg);
      border-color: #f5c2c7;
    }

    .info-box h3 {
      font-size: 0.85rem;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--muted);
      margin-bottom: 8px;
    }

    .info-box.alert-box h3 {
      color: var(--danger);
    }

    .info-value {
      font-size: 1.05rem;
      font-weight: 600;
      white-space: pre-line;
    }

    .contacts-list {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 12px;
      margin-top: 8px;
    }

    .contact-card {
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px;
      background: #fff;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }

    .call-btn {
      background: #198754;
      color: #fff;
      text-decoration: none;
      padding: 8px 12px;
      border-radius: 8px;
      font-weight: 700;
      font-size: 0.88rem;
      white-space: nowrap;
    }

    .qr-section {
      margin-top: 24px;
      padding-top: 20px;
      border-top: 1px solid var(--border);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 20px;
    }

    #qrcode {
      background: #fff;
      padding: 12px;
      border: 1px solid var(--border);
      border-radius: 12px;
      display: inline-block;
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 14px;
    }

    .form-group {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .form-group.full {
      grid-column: 1 / -1;
    }

    label {
      font-size: 0.88rem;
      font-weight: 600;
    }

    input, textarea, select {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid var(--border);
      border-radius: 10px;
      font-family: inherit;
      font-size: 0.95rem;
      background: #fff;
    }

    textarea {
      min-height: 76px;
      resize: vertical;
    }

    .actions {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 18px;
    }

    .btn {
      padding: 10px 16px;
      border-radius: 10px;
      border: none;
      font-weight: 700;
      cursor: pointer;
      font-size: 0.92rem;
    }

    .btn-primary {
      background: var(--primary);
      color: #fff;
    }

    .btn-primary:hover {
      background: var(--primary-dark);
    }

    .btn-secondary {
      background: #e9eff5;
      color: var(--text);
    }

    .status-msg {
      margin-top: 12px;
      font-size: 0.9rem;
      color: #198754;
      font-weight: 600;
    }

    @media print {
      body {
        background: #fff;
        padding: 0;
      }
      header, .tabs, .actions, .disclaimer {
        display: none !important;
      }
      .panel {
        box-shadow: none;
        border: 1px solid #ccc;
      }
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <div class="brand-badge">+</div>
        <div>
          <h1>Nexora</h1>
          <p>Identificación Médica QR — Pulsera o Tarjeta</p>
        </div>
      </div>
      <div class="tabs" role="tablist">
        <button class="tab-btn active" id="tabEmergency" onclick="switchTab('emergency')">Vista Emergencia</button>
        <button class="tab-btn" id="tabEdit" onclick="switchTab('edit')">Editar / Generar QR</button>
      </div>
    </header>

    <div class="disclaimer">
      <strong>Aviso importante:</strong> Esta herramienta tiene fines informativos y de apoyo en situaciones de emergencia. No sustituye los registros médicos oficiales ni la valoración de profesionales de la salud.
    </div>

    <!-- VISTA DE EMERGENCIA -->
    <section class="panel active" id="panelEmergency">
      <div class="emergency-header">
        <div>
          <div class="person-name" id="viewName">Valeria Mendoza Ríos</div>
          <div class="meta-line" id="viewMeta">Edad: 29 años · ID: NXR-2026-084</div>
        </div>
        <div class="blood-pill" id="viewBlood">Tipo de sangre: O+</div>
      </div>

      <div class="grid-2">
        <div class="info-box alert-box">
          <h3>Alergias críticas</h3>
          <div class="info-value" id="viewAllergies">Penicilina, mariscos</div>
        </div>
        <div class="info-box">
          <h3>Condiciones médicas</h3>
          <div class="info-value" id="viewConditions">Asma leve controlada</div>
        </div>
        <div class="info-box">
          <h3>Medicamentos actuales</h3>
          <div class="info-value" id="viewMedications">Inhalador de rescate (salbutamol) según necesidad</div>
        </div>
        <div class="info-box">
          <h3>Notas adicionales</h3>
          <div class="info-value" id="viewNotes">Lleva inhalador en mochila o bolso. Avisar a contacto principal.</div>
        </div>
      </div>

      <div>
        <h3 style="font-size: 0.9rem; text-transform: uppercase; color: var(--muted); letter-spacing: 0.04em;">
          Contactos de emergencia
        </h3>
        <div class="contacts-list" id="viewContacts"></div>
      </div>

      <div class="qr-section">
        <div>
          <h3 style="margin-bottom: 6px;">Código QR vinculado</h3>
          <p class="meta-line" style="max-width: 420px;">
            Escanea este código desde una pulsera o tarjeta Nexora para consultar un resumen rápido de los datos registrados.
          </p>
          <div class="actions">
            <button class="btn btn-secondary" onclick="downloadQR()">Descargar QR (PNG)</button>
            <button class="btn btn-secondary" onclick="window.print()">Imprimir tarjeta</button>
          </div>
        </div>
        <div id="qrcode"></div>
      </div>
    </section>

    <!-- VISTA EDITOR / GENERADOR QR -->
    <section class="panel" id="panelEdit">
      <h2 style="margin-bottom: 16px; font-size: 1.2rem;">Configurar información médica y QR</h2>
      <form id="medicalForm" onsubmit="saveData(event)">
        <div class="form-grid">
          <div class="form-group">
            <label for="inputName">Nombre completo</label>
            <input type="text" id="inputName" required />
          </div>
          <div class="form-group">
            <label for="inputAge">Edad</label>
            <input type="number" id="inputAge" min="0" max="125" required />
          </div>
          <div class="form-group">
            <label for="inputId">Identificador (ID Pulsera/Tarjeta)</label>
            <input type="text" id="inputId" required />
          </div>
          <div class="form-group">
            <label for="inputBlood">Tipo de sangre</label>
            <select id="inputBlood">
              <option value="O+">O+</option>
              <option value="O-">O-</option>
              <option value="A+">A+</option>
              <option value="A-">A-</option>
              <option value="B+">B+</option>
              <option value="B-">B-</option>
              <option value="AB+">AB+</option>
              <option value="AB-">AB-</option>
              <option value="No especificado">No especificado</option>
            </select>
          </div>
          <div class="form-group full">
            <label for="inputAllergies">Alergias</label>
            <textarea id="inputAllergies"></textarea>
          </div>
          <div class="form-group full">
            <label for="inputConditions">Condiciones médicas relevantes</label>
            <textarea id="inputConditions"></textarea>
          </div>
          <div class="form-group full">
            <label for="inputMedications">Medicamentos actuales</label>
            <textarea id="inputMedications"></textarea>
          </div>
          <div class="form-group">
            <label for="inputContact1Name">Contacto de emergencia 1 (Nombre y parentesco)</label>
            <input type="text" id="inputContact1Name" required />
          </div>
          <div class="form-group">
            <label for="inputContact1Phone">Teléfono contacto 1</label>
            <input type="tel" id="inputContact1Phone" required />
          </div>
          <div class="form-group">
            <label for="inputContact2Name">Contacto de emergencia 2 (Opcional)</label>
            <input type="text" id="inputContact2Name" />
          </div>
          <div class="form-group">
            <label for="inputContact2Phone">Teléfono contacto 2 (Opcional)</label>
            <input type="tel" id="inputContact2Phone" />
          </div>
          <div class="form-group full">
            <label for="inputNotes">Notas adicionales</label>
            <textarea id="inputNotes"></textarea>
          </div>
          <div class="form-group full">
            <label for="inputQrUrl">URL o texto destino del QR (deja vacío para codificar un resumen de emergencia)</label>
            <input type="text" id="inputQrUrl" placeholder="Ej. https://tu-dominio.com/emergencia/NXR-2026-084" />
          </div>
        </div>

        <div class="actions">
          <button type="submit" class="btn btn-primary">Guardar y actualizar QR</button>
          <button type="button" class="btn btn-secondary" onclick="resetDemo()">Restaurar ejemplo</button>
        </div>
        <div class="status-msg" id="statusMsg" aria-live="polite"></div>
      </form>
    </section>
  </div>

  <script>
    const STORAGE_KEY = "nexora_medical_profile_v1";

    const defaultProfile = {
      name: "Valeria Mendoza Ríos",
      age: "29",
      id: "NXR-2026-084",
      blood: "O+",
      allergies: "Penicilina, mariscos",
      conditions: "Asma leve controlada",
      medications: "Inhalador de rescate (salbutamol) según necesidad",
      contact1Name: "Carlos Mendoza (Padre)",
      contact1Phone: "5512345678",
      contact2Name: "Sofía Ríos (Hermana)",
      contact2Phone: "5587654321",
      notes: "Lleva inhalador en mochila o bolso. Avisar a contacto principal.",
      qrUrl: ""
    };

    function loadProfile() {
      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        return saved ? { ...defaultProfile, ...JSON.parse(saved) } : { ...defaultProfile };
      } catch {
        return { ...defaultProfile };
      }
    }

    function fillForm(data) {
      document.getElementById("inputName").value = data.name;
      document.getElementById("inputAge").value = data.age;
      document.getElementById("inputId").value = data.id;
      document.getElementById("inputBlood").value = data.blood;
      document.getElementById("inputAllergies").value = data.allergies;
      document.getElementById("inputConditions").value = data.conditions;
      document.getElementById("inputMedications").value = data.medications;
      document.getElementById("inputContact1Name").value = data.contact1Name;
      document.getElementById("inputContact1Phone").value = data.contact1Phone;
      document.getElementById("inputContact2Name").value = data.contact2Name;
      document.getElementById("inputContact2Phone").value = data.contact2Phone;
      document.getElementById("inputNotes").value = data.notes;
      document.getElementById("inputQrUrl").value = data.qrUrl;
    }

    function renderView(data) {
      document.getElementById("viewName").textContent = data.name || "Sin nombre";
      document.getElementById("viewMeta").textContent = `Edad: ${data.age || "—"} años · ID: ${data.id || "—"}`;
      document.getElementById("viewBlood").textContent = `Tipo de sangre: ${data.blood || "—"}`;
      document.getElementById("viewAllergies").textContent = data.allergies || "Ninguna reportada";
      document.getElementById("viewConditions").textContent = data.conditions || "Ninguna reportada";
      document.getElementById("viewMedications").textContent = data.medications || "Ninguno reportado";
      document.getElementById("viewNotes").textContent = data.notes || "Sin notas adicionales";

      const contactsContainer = document.getElementById("viewContacts");
      contactsContainer.innerHTML = "";

      const contacts = [
        { name: data.contact1Name, phone: data.contact1Phone },
        { name: data.contact2Name, phone: data.contact2Phone }
      ].filter(c => c.name || c.phone);

      contacts.forEach(c => {
        const cleanPhone = (c.phone || "").replace(/[^\d+]/g, "");
        const card = document.createElement("div");
        card.className = "contact-card";
        card.innerHTML = `
          <div>
            <div style="font-weight: 700;">${escapeHtml(c.name || "Contacto")}</div>
            <div class="meta-line">${escapeHtml(c.phone || "Sin teléfono")}</div>
          </div>
          ${cleanPhone ? `<a class="call-btn" href="tel:${cleanPhone}">Llamar</a>` : ""}
        `;
        contactsContainer.appendChild(card);
      });

      renderQR(data);
    }

    function renderQR(data) {
      const qrEl = document.getElementById("qrcode");
      qrEl.innerHTML = "";

      const payload = (data.qrUrl && data.qrUrl.trim())
        ? data.qrUrl.trim()
        : [
            `NEXORA EMERGENCIA (${data.id})`,
            `Nombre: ${data.name} (${data.age}a)`,
            `Sangre: ${data.blood}`,
            `Alergias: ${data.allergies || "Ninguna"}`,
            `Condiciones: ${data.conditions || "Ninguna"}`,
            `Medicamentos: ${data.medications || "Ninguno"}`,
            `Contacto 1: ${data.contact1Name} - ${data.contact1Phone}`
          ].join(" | ");

      if (typeof QRCode !== "undefined") {
        new QRCode(qrEl, {
          text: payload,
          width: 164,
          height: 164,
          correctLevel: QRCode.CorrectLevel.M
        });
      } else {
        qrEl.textContent = "Conéctate a internet para cargar la librería QR o ingresa una URL.";
      }
    }

    function saveData(event) {
      event.preventDefault();
      const updated = {
        name: document.getElementById("inputName").value.trim(),
        age: document.getElementById("inputAge").value.trim(),
        id: document.getElementById("inputId").value.trim(),
        blood: document.getElementById("inputBlood").value,
        allergies: document.getElementById("inputAllergies").value.trim(),
        conditions: document.getElementById("inputConditions").value.trim(),
        medications: document.getElementById("inputMedications").value.trim(),
        contact1Name: document.getElementById("inputContact1Name").value.trim(),
        contact1Phone: document.getElementById("inputContact1Phone").value.trim(),
        contact2Name: document.getElementById("inputContact2Name").value.trim(),
        contact2Phone: document.getElementById("inputContact2Phone").value.trim(),
        notes: document.getElementById("inputNotes").value.trim(),
        qrUrl: document.getElementById("inputQrUrl").value.trim()
      };

      localStorage.setItem(STORAGE_KEY, JSON.stringify(updated));
      renderView(updated);
      document.getElementById("statusMsg").textContent = "Datos guardados y código QR actualizado.";
      setTimeout(() => {
        document.getElementById("statusMsg").textContent = "";
      }, 3500);
    }

    function resetDemo() {
      localStorage.removeItem(STORAGE_KEY);
      const fresh = { ...defaultProfile };
      fillForm(fresh);
      renderView(fresh);
      document.getElementById("statusMsg").textContent = "Ejemplo restaurado.";
    }

    function switchTab(tab) {
      const isEmergency = tab === "emergency";
      document.getElementById("tabEmergency").classList.toggle("active", isEmergency);
      document.getElementById("tabEdit").classList.toggle("active", !isEmergency);
      document.getElementById("panelEmergency").classList.toggle("active", isEmergency);
      document.getElementById("panelEdit").classList.toggle("active", !isEmergency);
      if (isEmergency) {
        renderView(loadProfile());
      }
    }

    function downloadQR() {
      const canvas = document.querySelector("#qrcode canvas");
      const img = document.querySelector("#qrcode img");
      const link = document.createElement("a");
      link.download = "nexora-qr.png";
      if (canvas) {
        link.href = canvas.toDataURL("image/png");
        link.click();
      } else if (img && img.src) {
        link.href = img.src;
        link.click();
      }
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    window.addEventListener("DOMContentLoaded", () => {
      const profile = loadProfile();
      fillForm(profile);
      renderView(profile);
    });
  </script>
</body>
</html>
