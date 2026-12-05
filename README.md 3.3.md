

 <form id="upload-form">
  <input type="file" id="file-input" />
  <button type="submit">Загрузить</button>
</form>

<progress value="0.0" id="progress"></progress>

<script>
  const form = document.getElementById('upload-form');
  const progress = document.getElementById('progress');

  form.addEventListener('submit', (e) => {
    e.preventDefault();

    const file = document.getElementById('file-input').files[0];
    if (!file) return;

    // сбрасываем прогресс перед новой отправкой
    progress.value = 0.0;

    const xhr = new XMLHttpRequest();
    const formData = new FormData();
    formData.append('file', file);   // имя поля — 'file', см. примечание ниже

    xhr.open('POST', 'http://localhost:3333/upload');

    // прогресс ОТПРАВКИ тела запроса (не скачивания ответа)
    xhr.upload.addEventListener('progress', (e) => {
      if (e.lengthComputable) {
        progress.value = e.loaded / e.total;
      }
    });

    xhr.addEventListener('load', () => {
      if (xhr.status >= 200 && xhr.status < 300) {
        progress.value = 1.0;
      } else {
        // сервер вернул ошибку — уводим прогресс в конец, чтобы не «завис»
        progress.value = 1.0;
      }
    });

    xhr.addEventListener('error', () => {
      progress.value = 1.0;
    });

    xhr.send(formData);
  });
</script>