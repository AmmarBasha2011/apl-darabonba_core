# مكتبة darabonba_core للغة APL

مكتبة darabonba للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `darabonba`.

## التثبيت

```
عمار مكتبة تحميل darabonba_core
```

أو من داخل مشروعك:

```apl
استورد darabonba
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `darabonba`، فلازم تكون متسطبة:

```
pip install darabonba-core
```

## الكلمات اللي بتضيفها

**231 عنصراً عربياً** (الدوال: 219، الثوابت: 12).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `دارابونبا_بوليسي_إعادة_محاولة_أسّي_باكوف_بوليسي` | `darabonba.policy.retry.ExponentialBackoffPolicy` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_أسّي_باكوف_بوليسي_إلى_طبّق` | `darabonba.policy.retry.ExponentialBackoffPolicy.to_map` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_أسّي_باكوف_بوليسي_جلب_تأخير_وقت` | `darabonba.policy.retry.ExponentialBackoffPolicy.get_delay_time` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_إعادة_محاولة_بوليسي_كونتيكست` | `darabonba.policy.retry.RetryPolicyContext` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_إعادة_محاولة_خيارات` | `darabonba.policy.retry.RetryOptions` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_إعادة_محاولة_خيارات_إلى_طبّق` | `darabonba.policy.retry.RetryOptions.to_map` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_إعادة_محاولة_خيارات_فاليدات` | `darabonba.policy.retry.RetryOptions.validate` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_إعادة_محاولة_خيارات_فروم_طبّق` | `darabonba.policy.retry.RetryOptions.from_map` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_إعادة_محاولة_شرط` | `darabonba.policy.retry.RetryCondition` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_إعادة_محاولة_شرط_إلى_طبّق` | `darabonba.policy.retry.RetryCondition.to_map` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_إعادة_محاولة_شرط_فروم_طبّق` | `darabonba.policy.retry.RetryCondition.from_map` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_باكوف_بوليسي` | `darabonba.policy.retry.BackoffPolicy` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_باكوف_بوليسي_جديد_باكوف_بوليسي` | `darabonba.policy.retry.BackoffPolicy.new_backoff_policy` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_باكوف_بوليسي_جلب_تأخير_وقت` | `darabonba.policy.retry.BackoffPolicy.get_delay_time` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_ثابت_باكوف_بوليسي` | `darabonba.policy.retry.FixedBackoffPolicy` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_ثابت_باكوف_بوليسي_إلى_طبّق` | `darabonba.policy.retry.FixedBackoffPolicy.to_map` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_ثابت_باكوف_بوليسي_جلب_تأخير_وقت` | `darabonba.policy.retry.FixedBackoffPolicy.get_delay_time` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_جلب_باكوف_تأخير` | `darabonba.policy.retry.get_backoff_delay` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_عشوائي_باكوف_بوليسي` | `darabonba.policy.retry.RandomBackoffPolicy` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_عشوائي_باكوف_بوليسي_إلى_طبّق` | `darabonba.policy.retry.RandomBackoffPolicy.to_map` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_عشوائي_باكوف_بوليسي_جلب_تأخير_وقت` | `darabonba.policy.retry.RandomBackoffPolicy.get_delay_time` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_فول_تذبذب_باكوف_بوليسي` | `darabonba.policy.retry.FullJitterBackoffPolicy` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_فول_تذبذب_باكوف_بوليسي_إلى_طبّق` | `darabonba.policy.retry.FullJitterBackoffPolicy.to_map` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_فول_تذبذب_باكوف_بوليسي_جلب_تأخير_وقت` | `darabonba.policy.retry.FullJitterBackoffPolicy.get_delay_time` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_يكوال_تذبذب_باكوف_بوليسي` | `darabonba.policy.retry.EqualJitterBackoffPolicy` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_يكوال_تذبذب_باكوف_بوليسي_إلى_طبّق` | `darabonba.policy.retry.EqualJitterBackoffPolicy.to_map` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_يكوال_تذبذب_باكوف_بوليسي_جلب_تأخير_وقت` | `darabonba.policy.retry.EqualJitterBackoffPolicy.get_delay_time` | دالة |
| `دارابونبا_تاريخ_تاريخ` | `darabonba.date.Date` | دالة |
| `دارابونبا_تاريخ_تاريخ_UTC` | `darabonba.date.Date.UTC` | دالة |
| `دارابونبا_تاريخ_تاريخ_أسبوع_من_سنة` | `darabonba.date.Date.week_of_year` | دالة |
| `دارابونبا_تاريخ_تاريخ_أضف` | `darabonba.date.Date.add` | دالة |
| `دارابونبا_تاريخ_تاريخ_تيميستامب` | `darabonba.date.Date.timestamp` | دالة |
| `دارابونبا_تاريخ_تاريخ_ثانية` | `darabonba.date.Date.second` | دالة |
| `دارابونبا_تاريخ_تاريخ_دقيقة` | `darabonba.date.Date.minute` | دالة |
| `دارابونبا_تاريخ_تاريخ_ديف` | `darabonba.date.Date.diff` | دالة |
| `دارابونبا_تاريخ_تاريخ_ساعة` | `darabonba.date.Date.hour` | دالة |
| `دارابونبا_تاريخ_تاريخ_سترفتيم` | `darabonba.date.Date.strftime` | دالة |
| `دارابونبا_تاريخ_تاريخ_سنة` | `darabonba.date.Date.year` | دالة |
| `دارابونبا_تاريخ_تاريخ_سوب` | `darabonba.date.Date.sub` | دالة |
| `دارابونبا_تاريخ_تاريخ_شهر` | `darabonba.date.Date.month` | دالة |
| `دارابونبا_تاريخ_تاريخ_يوم_من_أسبوع` | `darabonba.date.Date.day_of_week` | دالة |
| `دارابونبا_تاريخ_تاريخ_يوم_من_شهر` | `darabonba.date.Date.day_of_month` | دالة |
| `دارابونبا_ديكوراتورس_ديبريكاتيد` | `darabonba.decorators.deprecated` | دالة |
| `دارابونبا_ديكوراتورس_نوع_تشيك` | `darabonba.decorators.type_check` | دالة |
| `دارابونبا_رقم_رقم` | `darabonba.number.Number` | دالة |
| `دارابونبا_رقم_رقم_إلى_رقم` | `darabonba.number.Number.to_number` | دالة |
| `دارابونبا_رونتيم_رونتيم_خيارات` | `darabonba.runtime.RuntimeOptions` | دالة |
| `دارابونبا_رونتيم_رونتيم_خيارات_إلى_طبّق` | `darabonba.runtime.RuntimeOptions.to_map` | دالة |
| `دارابونبا_رونتيم_رونتيم_خيارات_فاليدات` | `darabonba.runtime.RuntimeOptions.validate` | دالة |
| `دارابونبا_رونتيم_رونتيم_خيارات_فروم_طبّق` | `darabonba.runtime.RuntimeOptions.from_map` | دالة |
| `دارابونبا_رونتيم_يكستيندس_باراميتيرس` | `darabonba.runtime.ExtendsParameters` | دالة |
| `دارابونبا_رونتيم_يكستيندس_باراميتيرس_إلى_طبّق` | `darabonba.runtime.ExtendsParameters.to_map` | دالة |
| `دارابونبا_رونتيم_يكستيندس_باراميتيرس_فاليدات` | `darabonba.runtime.ExtendsParameters.validate` | دالة |
| `دارابونبا_رونتيم_يكستيندس_باراميتيرس_فروم_طبّق` | `darabonba.runtime.ExtendsParameters.from_map` | دالة |
| `دارابونبا_ريسبونس_دارا_ريسبونس` | `darabonba.response.DaraResponse` | دالة |
| `دارابونبا_ريكويست_دارا_ريكويست` | `darabonba.request.DaraRequest` | دالة |
| `دارابونبا_كور_TLS_فيرسيون` | `darabonba.core.TLSVersion` | دالة |
| `دارابونبا_كور_إنشاء_يبف_4_كونيكتيون` | `darabonba.core.create_ipv4_connection` | دالة |
| `دارابونبا_كور_دارا_كور` | `darabonba.core.DaraCore` | دالة |
| `دارابونبا_كور_دارا_كور_إلى_جسون_نص` | `darabonba.core.DaraCore.to_json_string` | دالة |
| `دارابونبا_كور_دارا_كور_إلى_رقم` | `darabonba.core.DaraCore.to_number` | دالة |
| `دارابونبا_كور_دارا_كور_إلى_ريدابل_تدفق` | `darabonba.core.DaraCore.to_readable_stream` | دالة |
| `دارابونبا_كور_دارا_كور_إلى_طبّق` | `darabonba.core.DaraCore.to_map` | دالة |
| `دارابونبا_كور_دارا_كور_اسينك_دو_اكتيون` | `darabonba.core.DaraCore.async_do_action` | دالة |
| `دارابونبا_كور_دارا_كور_اسينك_دو_س_اكتيون` | `darabonba.core.DaraCore.async_do_sse_action` | دالة |
| `دارابونبا_كور_دارا_كور_الو_إعادة_محاولة` | `darabonba.core.DaraCore.allow_retry` | دالة |
| `دارابونبا_كور_دارا_كور_بايتات_ريدابل` | `darabonba.core.DaraCore.bytes_readable` | دالة |
| `دارابونبا_كور_دارا_كور_جلب_ادابتير` | `darabonba.core.DaraCore.get_adapter` | دالة |
| `دارابونبا_كور_دارا_كور_جلب_باكوف_وقت` | `darabonba.core.DaraCore.get_backoff_time` | دالة |
| `دارابونبا_كور_دارا_كور_جلب_ريسبونس_بودي` | `darabonba.core.DaraCore.get_response_body` | دالة |
| `دارابونبا_كور_دارا_كور_دو_اكتيون` | `darabonba.core.DaraCore.do_action` | دالة |
| `دارابونبا_كور_دارا_كور_دو_س_اكتيون` | `darabonba.core.DaraCore.do_sse_action` | دالة |
| `دارابونبا_كور_دارا_كور_شاولد_إعادة_محاولة` | `darabonba.core.DaraCore.should_retry` | دالة |
| `دارابونبا_كور_دارا_كور_فروم_طبّق` | `darabonba.core.DaraCore.from_map` | دالة |
| `دارابونبا_كور_دارا_كور_كومبوس_ورل` | `darabonba.core.DaraCore.compose_url` | دالة |
| `دارابونبا_كور_دارا_كور_ميرج` | `darabonba.core.DaraCore.merge` | دالة |
| `دارابونبا_كور_دارا_كور_نوم` | `darabonba.core.DaraCore.sleep` | دالة |
| `دارابونبا_كور_دارا_كور_نوم_اسينك` | `darabonba.core.DaraCore.sleep_async` | دالة |
| `دارابونبا_كور_دارا_كور_هل_ريتريابل` | `darabonba.core.DaraCore.is_retryable` | دالة |
| `دارابونبا_كور_دارا_كور_هل_نول` | `darabonba.core.DaraCore.is_null` | دالة |
| `دارابونبا_ملف_ملف` | `darabonba.file.File` | دالة |
| `دارابونبا_ملف_ملف_إنشاء_اقرأ_تدفق` | `darabonba.file.File.create_read_stream` | دالة |
| `دارابونبا_ملف_ملف_إنشاء_اكتب_تدفق` | `darabonba.file.File.create_write_stream` | دالة |
| `دارابونبا_ملف_ملف_إنشاء_وقت` | `darabonba.file.File.create_time` | دالة |
| `دارابونبا_ملف_ملف_اقرأ` | `darabonba.file.File.read` | دالة |
| `دارابونبا_ملف_ملف_اكتب` | `darabonba.file.File.write` | دالة |
| `دارابونبا_ملف_ملف_طول` | `darabonba.file.File.length` | دالة |
| `دارابونبا_ملف_ملف_مسار` | `darabonba.file.File.path` | دالة |
| `دارابونبا_ملف_ملف_موديفي_وقت` | `darabonba.file.File.modify_time` | دالة |
| `دارابونبا_ملف_ملف_يكسيستس` | `darabonba.file.File.exists` | دالة |
| `دارابونبا_موديل_دارا_موديل` | `darabonba.model.DaraModel` | دالة |
| `دارابونبا_موديل_دارا_موديل_إلى_طبّق` | `darabonba.model.DaraModel.to_map` | دالة |
| `دارابونبا_موديل_دارا_موديل_فاليدات` | `darabonba.model.DaraModel.validate` | دالة |
| `دارابونبا_موديل_دارا_موديل_فاليدات_أدنى_طول` | `darabonba.model.DaraModel.validate_min_length` | دالة |
| `دارابونبا_موديل_دارا_موديل_فاليدات_أقصى_طول` | `darabonba.model.DaraModel.validate_max_length` | دالة |
| `دارابونبا_موديل_دارا_موديل_فاليدات_باتيرن` | `darabonba.model.DaraModel.validate_pattern` | دالة |
| `دارابونبا_موديل_دارا_موديل_فاليدات_ريكويريد` | `darabonba.model.DaraModel.validate_required` | دالة |
| `دارابونبا_موديل_دارا_موديل_فاليدات_ماكسيموم` | `darabonba.model.DaraModel.validate_maximum` | دالة |
| `دارابونبا_موديل_دارا_موديل_فاليدات_مينيموم` | `darabonba.model.DaraModel.validate_minimum` | دالة |
| `دارابونبا_موديل_دارا_موديل_فروم_طبّق` | `darabonba.model.DaraModel.from_map` | دالة |
| `دارابونبا_وتيلس_بايتات_بايتات` | `darabonba.utils.bytes.Bytes` | دالة |
| `دارابونبا_وتيلس_بايتات_بايتات_فروم` | `darabonba.utils.bytes.Bytes.from_` | دالة |
| `دارابونبا_وتيلس_تدفق_SSE_ريسبونس_غلاف` | `darabonba.utils.stream.SSEResponseWrapper` | دالة |
| `دارابونبا_وتيلس_تدفق_SSE_ريسبونس_غلاف_أغلق` | `darabonba.utils.stream.SSEResponseWrapper.close` | دالة |
| `دارابونبا_وتيلس_تدفق_SSE_ريسبونس_غلاف_اقرأ` | `darabonba.utils.stream.SSEResponseWrapper.read` | دالة |
| `دارابونبا_وتيلس_تدفق_أساس_تدفق` | `darabonba.utils.stream.BaseStream` | دالة |
| `دارابونبا_وتيلس_تدفق_أساس_تدفق_اقرأ` | `darabonba.utils.stream.BaseStream.read` | دالة |
| `دارابونبا_وتيلس_تدفق_تدفق` | `darabonba.utils.stream.Stream` | دالة |
| `دارابونبا_وتيلس_تدفق_تدفق_إلى_ريدابل` | `darabonba.utils.stream.Stream.to_readable` | دالة |
| `دارابونبا_وتيلس_تدفق_تدفق_إلى_وريتيبل` | `darabonba.utils.stream.Stream.to_writeable` | دالة |
| `دارابونبا_وتيلس_تدفق_تدفق_اقرأ` | `darabonba.utils.stream.Stream.read` | دالة |
| `دارابونبا_وتيلس_تدفق_تدفق_اقرأ_اس_بايتات` | `darabonba.utils.stream.Stream.read_as_bytes` | دالة |
| `دارابونبا_وتيلس_تدفق_تدفق_اقرأ_اس_بايتات_اسينك` | `darabonba.utils.stream.Stream.read_as_bytes_async` | دالة |
| `دارابونبا_وتيلس_تدفق_تدفق_اقرأ_اس_جسون` | `darabonba.utils.stream.Stream.read_as_json` | دالة |
| `دارابونبا_وتيلس_تدفق_تدفق_اقرأ_اس_جسون_اسينك` | `darabonba.utils.stream.Stream.read_as_json_async` | دالة |
| `دارابونبا_وتيلس_تدفق_تدفق_اقرأ_اس_س` | `darabonba.utils.stream.Stream.read_as_sse` | دالة |
| `دارابونبا_وتيلس_تدفق_تدفق_اقرأ_اس_س_اسينك` | `darabonba.utils.stream.Stream.read_as_sse_async` | دالة |
| `دارابونبا_وتيلس_تدفق_تدفق_اقرأ_اس_نص` | `darabonba.utils.stream.Stream.read_as_string` | دالة |
| `دارابونبا_وتيلس_تدفق_تدفق_اقرأ_اس_نص_اسينك` | `darabonba.utils.stream.Stream.read_as_string_async` | دالة |
| `دارابونبا_وتيلس_تدفق_تدفق_اكتب` | `darabonba.utils.stream.Stream.write` | دالة |
| `دارابونبا_وتيلس_تدفق_تدفق_بيب` | `darabonba.utils.stream.Stream.pipe` | دالة |
| `دارابونبا_وتيلس_تدفق_تزامن_SSE_ريسبونس_غلاف` | `darabonba.utils.stream.SyncSSEResponseWrapper` | دالة |
| `دارابونبا_وتيلس_تدفق_تزامن_SSE_ريسبونس_غلاف_أغلق` | `darabonba.utils.stream.SyncSSEResponseWrapper.close` | دالة |
| `دارابونبا_وتيلس_تدفق_تزامن_SSE_ريسبونس_غلاف_اقرأ` | `darabonba.utils.stream.SyncSSEResponseWrapper.read` | دالة |
| `دارابونبا_وتيلس_تدفق_ريدابل` | `darabonba.utils.stream.READABLE` | دالة |
| `دارابونبا_وتيلس_تدفق_وريتابل` | `darabonba.utils.stream.WRITABLE` | دالة |
| `دارابونبا_وتيلس_طبّق_طبّق` | `darabonba.utils.map.Map` | دالة |
| `دارابونبا_وتيلس_طبّق_طبّق_إلى_جسون` | `darabonba.utils.map.Map.to_json` | دالة |
| `دارابونبا_وتيلس_فاليداتيون_اسيرت_ينتيجير_بوسيتيف` | `darabonba.utils.validation.assert_integer_positive` | دالة |
| `دارابونبا_وتيلس_فاليداتيون_فاليدات_باتيرن` | `darabonba.utils.validation.validate_pattern` | دالة |
| `دارابونبا_وتيلس_فاليداتيون_هل_نول` | `darabonba.utils.validation.is_null` | دالة |
| `دارابونبا_وتيلس_فورم_فورم` | `darabonba.utils.form.Form` | دالة |
| `دارابونبا_وتيلس_فورم_فورم_إلى_فورم_نص` | `darabonba.utils.form.Form.to_form_string` | دالة |
| `دارابونبا_وتيلس_فورم_فورم_إلى_ملف_فورم` | `darabonba.utils.form.Form.to_file_form` | دالة |
| `دارابونبا_وتيلس_فورم_فورم_جلب_باونداري` | `darabonba.utils.form.Form.get_boundary` | دالة |
| `دارابونبا_وتيلس_فورم_ملف_فورم_ينبوت_تدفق` | `darabonba.utils.form.FileFormInputStream` | دالة |
| `دارابونبا_وتيلس_فورم_ملف_فورم_ينبوت_تدفق_اقرأ` | `darabonba.utils.form.FileFormInputStream.read` | دالة |
| `دارابونبا_وتيلس_فورم_ملف_فورم_ينبوت_تدفق_ريفريش` | `darabonba.utils.form.FileFormInputStream.refresh` | دالة |
| `دارابونبا_وتيلس_فورم_ملف_فورم_ينبوت_تدفق_ريفريش_كورسور` | `darabonba.utils.form.FileFormInputStream.refresh_cursor` | دالة |
| `دارابونبا_وتيلس_فورم_ملف_فورم_ينبوت_تدفق_ملف_نص` | `darabonba.utils.form.FileFormInputStream.file_str` | دالة |
| `دارابونبا_وتيلس_فورم_ملف_فيلد` | `darabonba.utils.form.FileField` | دالة |
| `دارابونبا_وتيلس_فورم_ملف_فيلد_إلى_طبّق` | `darabonba.utils.form.FileField.to_map` | دالة |
| `دارابونبا_وتيلس_فورم_ملف_فيلد_فاليدات` | `darabonba.utils.form.FileField.validate` | دالة |
| `دارابونبا_وتيلس_فورم_ملف_فيلد_فروم_طبّق` | `darabonba.utils.form.FileField.from_map` | دالة |
| `دارابونبا_وتيلس_كسمل_XML` | `darabonba.utils.xml.XML` | دالة |
| `دارابونبا_وتيلس_كسمل_XML_إلى_كسمل` | `darabonba.utils.xml.XML.to_xml` | دالة |
| `دارابونبا_وتيلس_كسمل_XML_بارس_كسمل` | `darabonba.utils.xml.XML.parse_xml` | دالة |
| `دارابونبا_وتيلس_لوجير_لوجير` | `darabonba.utils.logger.Logger` | دالة |
| `دارابونبا_وتيلس_لوجير_لوجير_خطأ` | `darabonba.utils.logger.Logger.error` | دالة |
| `دارابونبا_وتيلس_لوجير_لوجير_ديبوج` | `darabonba.utils.logger.Logger.debug` | دالة |
| `دارابونبا_وتيلس_لوجير_لوجير_سجل` | `darabonba.utils.logger.Logger.log` | دالة |
| `دارابونبا_وتيلس_لوجير_لوجير_ضبط_ليفيل` | `darabonba.utils.logger.Logger.set_level` | دالة |
| `دارابونبا_وتيلس_لوجير_لوجير_فورمات` | `darabonba.utils.logger.Logger.format` | دالة |
| `دارابونبا_وتيلس_لوجير_لوجير_كريتيكال` | `darabonba.utils.logger.Logger.critical` | دالة |
| `دارابونبا_وتيلس_لوجير_لوجير_معلومات` | `darabonba.utils.logger.Logger.info` | دالة |
| `دارابونبا_وتيلس_لوجير_لوجير_وارنينج` | `darabonba.utils.logger.Logger.warning` | دالة |
| `دارابونبا_ورل_ورل` | `darabonba.url.Url` | دالة |
| `دارابونبا_ورل_ورل_اوث` | `darabonba.url.Url.auth` | دالة |
| `دارابونبا_ورل_ورل_باثنام` | `darabonba.url.Url.pathname` | دالة |
| `دارابونبا_ورل_ورل_بارس` | `darabonba.url.Url.parse` | دالة |
| `دارابونبا_ورل_ورل_بروتوكول` | `darabonba.url.Url.protocol` | دالة |
| `دارابونبا_ورل_ورل_بورت` | `darabonba.url.Url.port` | دالة |
| `دارابونبا_ورل_ورل_بيرسينت_ينكود` | `darabonba.url.Url.percent_encode` | دالة |
| `دارابونبا_ورل_ورل_جديد_ورل` | `darabonba.url.Url.new_url` | دالة |
| `دارابونبا_ورل_ورل_سيرتش` | `darabonba.url.Url.search` | دالة |
| `دارابونبا_ورل_ورل_مسار` | `darabonba.url.Url.path` | دالة |
| `دارابونبا_ورل_ورل_مسار_ينكود` | `darabonba.url.Url.path_encode` | دالة |
| `دارابونبا_ورل_ورل_هاش` | `darabonba.url.Url.hash` | دالة |
| `دارابونبا_ورل_ورل_هريف` | `darabonba.url.Url.href` | دالة |
| `دارابونبا_ورل_ورل_هوست` | `darabonba.url.Url.host` | دالة |
| `دارابونبا_ورل_ورل_هوستنام` | `darabonba.url.Url.hostname` | دالة |
| `دارابونبا_ورل_ورل_ورل_ينكود` | `darabonba.url.Url.url_encode` | دالة |
| `دارابونبا_ويبسوكيت_افتراضي_ويب_سوكيت_كلينت` | `darabonba.websocket.DefaultWebSocketClient` | دالة |
| `دارابونبا_ويبسوكيت_افتراضي_ويب_سوكيت_كلينت_أغلق` | `darabonba.websocket.DefaultWebSocketClient.close` | دالة |
| `دارابونبا_ويبسوكيت_افتراضي_ويب_سوكيت_كلينت_جلب_سيسيون_معلومات` | `darabonba.websocket.DefaultWebSocketClient.get_session_info` | دالة |
| `دارابونبا_ويبسوكيت_افتراضي_ويب_سوكيت_كلينت_ديسكونيكت` | `darabonba.websocket.DefaultWebSocketClient.disconnect` | دالة |
| `دارابونبا_ويبسوكيت_افتراضي_ويب_سوكيت_كلينت_ريكونيكت` | `darabonba.websocket.DefaultWebSocketClient.reconnect` | دالة |
| `دارابونبا_ويبسوكيت_افتراضي_ويب_سوكيت_كلينت_ريكونيكت_جراسيفولي` | `darabonba.websocket.DefaultWebSocketClient.reconnect_gracefully` | دالة |
| `دارابونبا_ويبسوكيت_افتراضي_ويب_سوكيت_كلينت_سيند_بيناري` | `darabonba.websocket.DefaultWebSocketClient.send_binary` | دالة |
| `دارابونبا_ويبسوكيت_افتراضي_ويب_سوكيت_كلينت_سيند_نص` | `darabonba.websocket.DefaultWebSocketClient.send_text` | دالة |
| `دارابونبا_ويبسوكيت_افتراضي_ويب_سوكيت_كلينت_كونفيجور_بروكسي` | `darabonba.websocket.DefaultWebSocketClient.configure_proxy` | دالة |
| `دارابونبا_ويبسوكيت_افتراضي_ويب_سوكيت_كلينت_كونفيجور_تلس` | `darabonba.websocket.DefaultWebSocketClient.configure_tls` | دالة |
| `دارابونبا_ويبسوكيت_افتراضي_ويب_سوكيت_كلينت_كونفيجور_سوكس_5_بروكسي` | `darabonba.websocket.DefaultWebSocketClient.configure_socks5_proxy` | دالة |
| `دارابونبا_ويبسوكيت_افتراضي_ويب_سوكيت_كلينت_كونفيجور_هتب_بروكسي` | `darabonba.websocket.DefaultWebSocketClient.configure_http_proxy` | دالة |
| `دارابونبا_ويبسوكيت_افتراضي_ويب_سوكيت_كلينت_كونيكت` | `darabonba.websocket.DefaultWebSocketClient.connect` | دالة |
| `دارابونبا_ويبسوكيت_افتراضي_ويب_سوكيت_كلينت_هل_كونيكتيد` | `darabonba.websocket.DefaultWebSocketClient.is_connected` | دالة |
| `دارابونبا_ويبسوكيت_بويلد_ويبسوكيت_ورل` | `darabonba.websocket.build_websocket_url` | دالة |
| `دارابونبا_ويبسوكيت_جديد_افتراضي_ويبسوكيت_كلينت` | `darabonba.websocket.new_default_websocket_client` | دالة |
| `دارابونبا_ويبسوكيت_جديد_ويبسوكيت_ريسبونس` | `darabonba.websocket.new_websocket_response` | دالة |
| `دارابونبا_ويبسوكيت_جديد_ويبسوكيت_كلينت_اند_كونيكت` | `darabonba.websocket.new_websocket_client_and_connect` | دالة |
| `دارابونبا_ويبسوكيت_جلب_ويب_سوكيت_أقصى_ريكونيكت_تيميس` | `darabonba.websocket.get_web_socket_max_reconnect_times` | دالة |
| `دارابونبا_ويبسوكيت_جلب_ويب_سوكيت_اكتب_مهلة` | `darabonba.websocket.get_web_socket_write_timeout` | دالة |
| `دارابونبا_ويبسوكيت_جلب_ويب_سوكيت_بونج_مهلة` | `darabonba.websocket.get_web_socket_pong_timeout` | دالة |
| `دارابونبا_ويبسوكيت_جلب_ويب_سوكيت_بينج_ينتيرفال` | `darabonba.websocket.get_web_socket_ping_interval` | دالة |
| `دارابونبا_ويبسوكيت_جلب_ويب_سوكيت_ريكونيكت_ينتيرفال` | `darabonba.websocket.get_web_socket_reconnect_interval` | دالة |
| `دارابونبا_ويبسوكيت_جلب_ويب_سوكيت_هاندشاك_مهلة` | `darabonba.websocket.get_web_socket_handshake_timeout` | دالة |
| `دارابونبا_ويبسوكيت_جلب_ويب_سوكيت_هاندلير` | `darabonba.websocket.get_web_socket_handler` | دالة |
| `دارابونبا_ويبسوكيت_جلب_ويب_سوكيت_ينابل_ريكونيكت` | `darabonba.websocket.get_web_socket_enable_reconnect` | دالة |
| `دارابونبا_ويبسوكيت_جلب_يبف_4_فقط` | `darabonba.websocket.get_ipv4_only` | دالة |
| `دارابونبا_ويبسوكيت_كونفيرت_إلى_ويبسوكيت_ميساج_نوع` | `darabonba.websocket.convert_to_websocket_message_type` | دالة |
| `دارابونبا_ويبسوكيت_مجرد_ويب_سوكيت_هاندلير` | `darabonba.websocket.AbstractWebSocketHandler` | دالة |
| `دارابونبا_ويبسوكيت_ويب_سوكيت_سيسيون_معلومات` | `darabonba.websocket.WebSocketSessionInfo` | دالة |
| `دارابونبا_ويبسوكيت_ويب_سوكيت_ميساج` | `darabonba.websocket.WebSocketMessage` | دالة |
| `دارابونبا_ويبسوكيت_ويب_سوكيت_ميساج_نوع` | `darabonba.websocket.WebSocketMessageType` | دالة |
| `دارابونبا_ويبسوكيت_ويب_سوكيت_هاندلير` | `darabonba.websocket.WebSocketHandler` | دالة |
| `دارابونبا_ويبسوكيت_ويب_سوكيت_هاندلير_بعد_كونيكتيون_كلوسيد` | `darabonba.websocket.WebSocketHandler.after_connection_closed` | دالة |
| `دارابونبا_ويبسوكيت_ويب_سوكيت_هاندلير_بعد_كونيكتيون_يستابليشيد` | `darabonba.websocket.WebSocketHandler.after_connection_established` | دالة |
| `دارابونبا_ويبسوكيت_ويب_سوكيت_هاندلير_هاندل_خطأ` | `darabonba.websocket.WebSocketHandler.handle_error` | دالة |
| `دارابونبا_ويبسوكيت_ويب_سوكيت_هاندلير_هاندل_راو_ميساج` | `darabonba.websocket.WebSocketHandler.handle_raw_message` | دالة |
| `دارابونبا_يفينت_يفينت` | `darabonba.event.Event` | دالة |
| `دارابونبا_يفينت_يفينت_إلى_طبّق` | `darabonba.event.Event.to_map` | دالة |
| `دارابونبا_يفينت_يفينت_فاليدات` | `darabonba.event.Event.validate` | دالة |
| `دارابونبا_يفينت_يفينت_فروم_طبّق` | `darabonba.event.Event.from_map` | دالة |
| `دارابونبا_يكسيبتيونس_إعادة_محاولة_خطأ` | `darabonba.exceptions.RetryError` | دالة |
| `دارابونبا_يكسيبتيونس_دارا_استثناء` | `darabonba.exceptions.DaraException` | دالة |
| `دارابونبا_يكسيبتيونس_ريسبونس_استثناء` | `darabonba.exceptions.ResponseException` | دالة |
| `دارابونبا_يكسيبتيونس_ريكويريد_ارجومينت_استثناء` | `darabonba.exceptions.RequiredArgumentException` | دالة |
| `دارابونبا_يكسيبتيونس_فاليدات_استثناء` | `darabonba.exceptions.ValidateException` | دالة |
| `دارابونبا_يكسيبتيونس_ونريتريابل_استثناء` | `darabonba.exceptions.UnretryableException` | دالة |
| `دارابونبا_بوليسي_إعادة_محاولة_MAX_DELAY_TIME` | `darabonba.policy.retry.MAX_DELAY_TIME` | ثابت |
| `دارابونبا_بوليسي_إعادة_محاولة_MIN_DELAY_TIME` | `darabonba.policy.retry.MIN_DELAY_TIME` | ثابت |
| `دارابونبا_كور_MAX_DELAY_TIME` | `darabonba.core.MAX_DELAY_TIME` | ثابت |
| `دارابونبا_كور_MIN_DELAY_TIME` | `darabonba.core.MIN_DELAY_TIME` | ثابت |
| `دارابونبا_كور_افتراضي_POOL_SIZE` | `darabonba.core.DEFAULT_POOL_SIZE` | ثابت |
| `دارابونبا_كور_افتراضي_POOL_أقصى_حجم` | `darabonba.core.DEFAULT_POOL_MAXSIZE` | ثابت |
| `دارابونبا_كور_افتراضي_READ_مهلة` | `darabonba.core.DEFAULT_READ_TIMEOUT` | ثابت |
| `دارابونبا_كور_افتراضي_كونيكت_مهلة` | `darabonba.core.DEFAULT_CONNECT_TIMEOUT` | ثابت |
| `دارابونبا_ويبسوكيت_STATE_ديسكونيكتيد` | `darabonba.websocket.STATE_DISCONNECTED` | ثابت |
| `دارابونبا_ويبسوكيت_STATE_ديسكونيكتينج` | `darabonba.websocket.STATE_DISCONNECTING` | ثابت |
| `دارابونبا_ويبسوكيت_STATE_كونيكتيد` | `darabonba.websocket.STATE_CONNECTED` | ثابت |
| `دارابونبا_ويبسوكيت_STATE_كونيكتينج` | `darabonba.websocket.STATE_CONNECTING` | ثابت |
