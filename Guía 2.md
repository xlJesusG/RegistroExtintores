const ROOT_FOLDER_NAME = 'Registro de Extintores';
const IMAGES_FOLDER_NAME = 'Imágenes';
const CORPORATE_EMAIL = 'correo-corporativo@empresa.com';
const DEFAULT_COMPANY_NAME = 'S.L García | Seguridad Laboral';

const MESES_ES = [
  'Enero', 'Febrero', 'Marzo', 'Abril', 'Mayo', 'Junio',
  'Julio', 'Agosto', 'Septiembre', 'Octubre', 'Noviembre', 'Diciembre'
];

const SHEET_HEADERS = [
  'N° Extintor',
  'Serial',
  'Ubicación',
  'Detalle Ubicación',
  'Agente Extintor',
  'Capacidad',
  'Operativo',
  'Percutado',
  'Req. Mantenimiento',
  'Pintura',
  'Válvulas',
  'Leyenda',
  'Contenedor',
  'Manija',
  'Mangueras',
  'Ruedas',
  'Prueba Hidrostática',
  'Fecha Registro',
  'Enlace Foto',
  'Observaciones',
  'Responsable',
  'Actualizado En'
];

function doGet(e) {
  return ContentService
    .createTextOutput(JSON.stringify({
      status: 'ok',
      app: 'REEXT',
      timestamp: new Date().toISOString()
    }))
    .setMimeType(ContentService.MimeType.JSON);
}

function doPost(e) {
  try {
    if (!e || !e.postData || !e.postData.contents) {
      return jsonResponse({ ok: false, error: 'Payload vacío' });
    }

    const payload = JSON.parse(e.postData.contents);
    const extintores = Array.isArray(payload.extintores) ? payload.extintores : [];
    const empresa = (payload.empresa || DEFAULT_COMPANY_NAME).toString().trim();
    const responsable = (payload.responsable || 'No especificado').toString().trim();

    const now = new Date();
    const yearStr = String(payload.anio || now.getFullYear());
    const monthIndex = typeof payload.mesIndex === 'number' && payload.mesIndex >= 0 && payload.mesIndex <= 11
      ? payload.mesIndex
      : now.getMonth();
    const monthName = payload.mesNombre || MESES_ES[monthIndex];

    const rootFolder = getOrCreateSubFolder(DriveApp.getRootFolder(), ROOT_FOLDER_NAME);
    const yearFolder = getOrCreateSubFolder(rootFolder, yearStr);
    const monthFolder = getOrCreateSubFolder(yearFolder, monthName);
    const imagesFolder = getOrCreateSubFolder(monthFolder, IMAGES_FOLDER_NAME);

    const sheetFileName = `Extintores_${monthName}_${yearStr}`;
    const ss = getOrCreateMonthlySpreadsheet(monthFolder, sheetFileName);
    const sheet = ss.getSheets()[0];
    ensureHeaders(sheet);

    const existingSerialRowMap = buildSerialRowMap(sheet);
    let photosSavedCount = 0;
    const timestampNow = Utilities.formatDate(now, Session.getScriptTimeZone(), 'dd/MM/yyyy HH:mm:ss');

    extintores.forEach((ext, index) => {
      const serialClean = sanitizeSerial(ext.serial || `SIN_SERIAL_${index + 1}`);
      let fotoUrl = ext.fotoUrl || '';

      if (ext.fotoBase64 && typeof ext.fotoBase64 === 'string' && ext.fotoBase64.trim() !== '') {
        const savedFile = saveOrOverwriteSerialImage(imagesFolder, serialClean, ext.fotoBase64);
        if (savedFile) {
          fotoUrl = savedFile.getUrl();
          photosSavedCount++;
        }
      }

      const cond = ext.condicion || {};
      const fechaRegistro = ext.fechaRealizacion || timestampNow;

      const rowData = [
        ext.num || String(index + 1).padStart(3, '0'),
        serialClean,
        ext.ubicacion || '',
        ext.detalleUbic || '',
        ext.agente || '',
        ext.capacidad || '',
        cond.operativo || 'Si',
        cond.percutado || 'No',
        cond.mantenimiento || 'No',
        cond.pintura || 'Bien',
        cond.valvulas || 'Bien',
        cond.leyenda || 'Bien',
        cond.contenedor || 'Bien',
        cond.manija || 'Bien',
        cond.mangueras || 'Bien',
        cond.ruedas || 'Bien',
        ext.fechaHidroTexto || '',
        fechaRegistro,
        fotoUrl,
        ext.obs || '',
        responsable,
        timestampNow
      ];

      if (existingSerialRowMap.has(serialClean)) {
        const existingRow = existingSerialRowMap.get(serialClean);
        const prevFechaRegistro = sheet.getRange(existingRow, 18).getValue();
        if (prevFechaRegistro) {
          rowData[17] = prevFechaRegistro;
        }
        sheet.getRange(existingRow, 1, 1, rowData.length).setValues([rowData]);
      } else {
        sheet.appendRow(rowData);
        existingSerialRowMap.set(serialClean, sheet.getLastRow());
      }
    });

    const folderPath = `${ROOT_FOLDER_NAME} / ${yearStr} / ${monthName} / ${IMAGES_FOLDER_NAME}`;
    const sheetUrl = ss.getUrl();
    const monthFolderUrl = monthFolder.getUrl();
    const imagesFolderUrl = imagesFolder.getUrl();

    if (payload.sendEmail !== false && CORPORATE_EMAIL && CORPORATE_EMAIL.indexOf('@') > -1) {
      enviarNotificacionCorreo({
        empresa: empresa,
        responsable: responsable,
        folderPath: folderPath,
        totalInspected: extintores.length,
        photosSavedCount: photosSavedCount,
        sheetUrl: sheetUrl,
        monthFolderUrl: monthFolderUrl,
        imagesFolderUrl: imagesFolderUrl,
        periodo: `${monthName} ${yearStr}`
      });
    }

    return jsonResponse({
      ok: true,
      totalInspected: extintores.length,
      photosSavedCount: photosSavedCount,
      folderPath: folderPath,
      sheetUrl: sheetUrl,
      monthFolderUrl: monthFolderUrl,
      imagesFolderUrl: imagesFolderUrl
    });
  } catch (err) {
    return jsonResponse({
      ok: false,
      error: err && err.message ? err.message : String(err)
    });
  }
}

function getOrCreateSubFolder(parentFolder, folderName) {
  const folders = parentFolder.getFoldersByName(folderName);
  if (folders.hasNext()) {
    return folders.next();
  }
  return parentFolder.createFolder(folderName);
}

function getOrCreateMonthlySpreadsheet(monthFolder, fileName) {
  const files = monthFolder.getFilesByName(fileName);
  while (files.hasNext()) {
    const file = files.next();
    if (!file.isTrashed() && file.getMimeType() === MimeType.GOOGLE_SHEETS) {
      return SpreadsheetApp.openById(file.getId());
    }
  }

  const ss = SpreadsheetApp.create(fileName);
  const file = DriveApp.getFileById(ss.getId());
  file.moveTo(monthFolder);
  return ss;
}

function ensureHeaders(sheet) {
  if (sheet.getLastRow() === 0) {
    sheet.appendRow(SHEET_HEADERS);
    sheet.setFrozenRows(1);
  }
}

function buildSerialRowMap(sheet) {
  const map = new Map();
  const lastRow = sheet.getLastRow();
  if (lastRow < 2) return map;

  const serials = sheet.getRange(2, 2, lastRow - 1, 1).getValues();
  for (let i = 0; i < serials.length; i++) {
    const val = sanitizeSerial(String(serials[i][0] || ''));
    if (val && !map.has(val)) {
      map.set(val, i + 2);
    }
  }
  return map;
}

function sanitizeSerial(serial) {
  return String(serial || '')
    .trim()
    .toUpperCase()
    .replace(/[\\/:*?"<>|\s]+/g, '_');
}

function saveOrOverwriteSerialImage(imagesFolder, serialClean, base64Input) {
  const cleanBase64 = base64Input.includes(',')
    ? base64Input.split(',')[1]
    : base64Input;

  const bytes = Utilities.base64Decode(cleanBase64);
  const fileName = `${serialClean}.jpg`;
  const blob = Utilities.newBlob(bytes, 'image/jpeg', fileName);

  const existingFiles = imagesFolder.getFilesByName(fileName);
  while (existingFiles.hasNext()) {
    const oldFile = existingFiles.next();
    if (!oldFile.isTrashed()) {
      oldFile.setTrashed(true);
    }
  }

  return imagesFolder.createFile(blob);
}

function enviarNotificacionCorreo(info) {
  const subject = `[REEXT] Reporte Mensual de Extintores (${info.periodo}) - ${info.empresa}`;
  const body = [
    `Reporte de sincronización - ${info.empresa}`,
    `Responsable: ${info.responsable}`,
    `Período: ${info.periodo}`,
    `Ruta en Drive: ${info.folderPath}`,
    ``,
    `Resumen:`,
    `- Extintores inspeccionados: ${info.totalInspected}`,
    `- Fotografías guardadas/actualizadas: ${info.photosSavedCount}`,
    ``,
    `Enlaces directos en Google Drive:`,
    `- Hoja mensual: ${info.sheetUrl}`,
    `- Carpeta del mes: ${info.monthFolderUrl}`,
    `- Carpeta Imágenes: ${info.imagesFolderUrl}`
  ].join('\n');

  MailApp.sendEmail({
    to: CORPORATE_EMAIL,
    subject: subject,
    body: body
  });
}

function jsonResponse(obj) {
  return ContentService
    .createTextOutput(JSON.stringify(obj))
    .setMimeType(ContentService.MimeType.JSON);
}
