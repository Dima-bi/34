
<script>
  const titleEl = document.getElementById('polltitle');
  const answersEl = document.getElementById('poll__answers');

  fetch('http://localhost:3333/poll')
    .then((res) => {
      if (!res.ok) throw new Error('HTTP ' + res.status);
      return res.json();
    })
    .then((data) => {
      const poll = data.data;

      // вопрос
      titleEl.textContent = poll.title;

      // кнопки ответов
      const html = poll.answers.map((a) =>
        '<button class="poll__answer">' + a + '</button>'
      ).join('');
      answersEl.innerHTML = html;

      // клик по любой кнопке ответа
      answersEl.addEventListener('click', (e) => {
        if (e.target.classList.contains('poll__answer')) {
          alert('Спасибо, ваш голос засчитан!');
        }
      });
    })
    .catch((err) => {
      titleEl.textContent = 'Не удалось загрузить опрос';
      answersEl.innerHTML = '';
    });
</script>
 