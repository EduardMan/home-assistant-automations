# Настройка контроля умных колонок

1. Скопируйте [общий шаблон](../custom_templates/smart_speaker_health_v_1_0.jinja) в `config/custom_templates/` и выполните действие `homeassistant.reload_custom_templates`. Повторите этот шаг при обновлении макросов.
2. Создайте четыре хелпера `Smart speakers …` по файлам в [Device health](../Helpers/Device%20health/). При обновлении существующего счётчика облачного режима замените его шаблон `state`. Укажите ожидаемое количество колонок.
3. Для каждой колонки создайте [хелпер доступности](../Helpers/Device%20health%20availability/Smart%20speaker%20availability%20%28v1.0%29.yaml), подставьте её `media_player` и привяжите хелпер к устройству. Назначьте лейбл `smart_speaker` медиаплееру и хелперам.
4. Обновите общие хелперы `Device health mismatch count` и `Device health unavailable count`, включая шаблоны доступности. Установите три автоматизации `Smart speakers … checker`, обновлённые системные checker и дашборд Admin Controls v1.7.
