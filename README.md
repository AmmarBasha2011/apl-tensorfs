Last updated: 2026-12-06

# مكتبة tensorfs للغة APL

مكتبة tensorfs للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `tensorfs`.

## التثبيت

```
عمار مكتبة تحميل tensorfs
```

أو من داخل مشروعك:

```apl
استورد tensorfs
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `tensorfs`، فلازم تكون متسطبة:

```
pip install tensorfs
```

## الكلمات اللي بتضيفها

**268 عنصراً عربياً** (الدوال: 264، الثوابت: 4).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `تينسورفس_ابي_افتح` | `tensorfs.api.open` | دالة |
| `تينسورفس_ابي_تشيكبوينت_ملف` | `tensorfs.api.CheckpointFile` | دالة |
| `تينسورفس_ابي_تشيكبوينت_ملف_أغلق` | `tensorfs.api.CheckpointFile.close` | دالة |
| `تينسورفس_ابي_تشيكبوينت_ملف_ابحث` | `tensorfs.api.CheckpointFile.seek` | دالة |
| `تينسورفس_ابي_تشيكبوينت_ملف_تيل` | `tensorfs.api.CheckpointFile.tell` | دالة |
| `تينسورفس_ابي_تشيكبوينت_ملف_ريدابل` | `tensorfs.api.CheckpointFile.readable` | دالة |
| `تينسورفس_ابي_تشيكبوينت_ملف_ريدينتو` | `tensorfs.api.CheckpointFile.readinto` | دالة |
| `تينسورفس_ابي_تشيكبوينت_ملف_سيكابل` | `tensorfs.api.CheckpointFile.seekable` | دالة |
| `تينسورفس_ابي_دونلود_ملف` | `tensorfs.api.download_file` | دالة |
| `تينسورفس_ابي_عرض` | `tensorfs.api.view` | دالة |
| `تينسورفس_ابي_كومبونينت_وريتير` | `tensorfs.api.ComponentWriter` | دالة |
| `تينسورفس_ابي_كومبونينت_وريتير_اسيت` | `tensorfs.api.ComponentWriter.asset` | دالة |
| `تينسورفس_ابي_كومبونينت_وريتير_انسخ` | `tensorfs.api.ComponentWriter.copy` | دالة |
| `تينسورفس_ابي_كومبونينت_وريتير_بوت` | `tensorfs.api.ComponentWriter.put` | دالة |
| `تينسورفس_ابي_كومبونينت_وريتير_بوت_ينكوديد` | `tensorfs.api.ComponentWriter.put_encoded` | دالة |
| `تينسورفس_ابي_كومبونينت_وريتير_وردير` | `tensorfs.api.ComponentWriter.order` | دالة |
| `تينسورفس_ابي_كومبونينت_وريتير_يملك` | `tensorfs.api.ComponentWriter.has` | دالة |
| `تينسورفس_ابي_كونفيجور` | `tensorfs.api.configure` | دالة |
| `تينسورفس_ابي_كونفيرت_إلى_كوزيتينسورس` | `tensorfs.api.convert_to_cozytensors` | دالة |
| `تينسورفس_ابي_ماتيرياليز` | `tensorfs.api.materialize` | دالة |
| `تينسورفس_ابي_وبلود_فولدير` | `tensorfs.api.upload_folder` | دالة |
| `تينسورفس_ابي_وريتير` | `tensorfs.api.Writer` | دالة |
| `تينسورفس_ابي_وريتير_اباندون` | `tensorfs.api.Writer.abandon` | دالة |
| `تينسورفس_ابي_وريتير_بيبيلين` | `tensorfs.api.Writer.pipeline` | دالة |
| `تينسورفس_ابي_وريتير_كوانتيز` | `tensorfs.api.Writer.quantize` | دالة |
| `تينسورفس_ابي_وريتير_كومبونينت` | `tensorfs.api.Writer.component` | دالة |
| `تينسورفس_ابي_وريتير_كوميت` | `tensorfs.api.Writer.commit` | دالة |
| `تينسورفس_ابي_وريتير_نورماليز_بف_16` | `tensorfs.api.Writer.normalize_bf16` | دالة |
| `تينسورفس_ابي_وريتير_يملك` | `tensorfs.api.Writer.has` | دالة |
| `تينسورفس_ابي_يندبوينت` | `tensorfs.api.Endpoint` | دالة |
| `تينسورفس_ابي_يندبوينت_ريسولف` | `tensorfs.api.Endpoint.resolve` | دالة |
| `تينسورفس_اري` | `tensorfs.Array` | دالة |
| `تينسورفس_اري_توبيتيس` | `tensorfs.Array.tobytes` | دالة |
| `تينسورفس_بيبيلين` | `tensorfs.Pipeline` | دالة |
| `تينسورفس_تشيكبوينت` | `tensorfs.Checkpoint` | دالة |
| `تينسورفس_تشيكبوينت_أغلق` | `tensorfs.Checkpoint.close` | دالة |
| `تينسورفس_تشيكبوينت_افتح_ملف` | `tensorfs.Checkpoint.open_file` | دالة |
| `تينسورفس_تشيكبوينت_اكتب_ملف` | `tensorfs.Checkpoint.write_file` | دالة |
| `تينسورفس_تشيكبوينت_دونلود` | `tensorfs.Checkpoint.download` | دالة |
| `تينسورفس_تشيكبوينت_فيريفي` | `tensorfs.Checkpoint.verify` | دالة |
| `تينسورفس_تشيكبوينت_ميسينج` | `tensorfs.Checkpoint.missing` | دالة |
| `تينسورفس_تينسور_ميتاداتا` | `tensorfs.TensorMetadata` | دالة |
| `تينسورفس_تينسورس` | `tensorfs.Tensors` | دالة |
| `تينسورفس_تينسورس_اقرأ` | `tensorfs.Tensors.read` | دالة |
| `تينسورفس_تينسورس_اقرأ_ينتو` | `tensorfs.Tensors.read_into` | دالة |
| `تينسورفس_تينسورس_جلب` | `tensorfs.Tensors.get` | دالة |
| `تينسورفس_تينسورس_عناصر` | `tensorfs.Tensors.items` | دالة |
| `تينسورفس_تينسورس_قيم` | `tensorfs.Tensors.values` | دالة |
| `تينسورفس_تينسورس_مفاتيح` | `tensorfs.Tensors.keys` | دالة |
| `تينسورفس_خطأ` | `tensorfs.Error` | دالة |
| `تينسورفس_ديسك_فول_خطأ` | `tensorfs.DiskFullError` | دالة |
| `تينسورفس_ديفيك_ميموري_خطأ` | `tensorfs.DeviceMemoryError` | دالة |
| `تينسورفس_ديكود_خطأ` | `tensorfs.DecodeError` | دالة |
| `تينسورفس_دينيد_خطأ` | `tensorfs.DeniedError` | دالة |
| `تينسورفس_راو_جزء` | `tensorfs.raw.Part` | دالة |
| `تينسورفس_راو_كوانتيزاتيون_إحصاءات` | `tensorfs.raw.QuantizationStats` | دالة |
| `تينسورفس_ستوراج_خطأ` | `tensorfs.StorageError` | دالة |
| `تينسورفس_سيلينج` | `tensorfs.Ceiling` | دالة |
| `تينسورفس_فارينا_ابي_افتح` | `tensorfs.varena.api.open` | دالة |
| `تينسورفس_فارينا_ابي_الوكاتيون` | `tensorfs.varena.api.Allocation` | دالة |
| `تينسورفس_فارينا_ابي_الوكاتيون_ريكورد_تدفق` | `tensorfs.varena.api.Allocation.record_stream` | دالة |
| `تينسورفس_فارينا_ابي_بلان` | `tensorfs.varena.api.Plan` | دالة |
| `تينسورفس_فارينا_ابي_بلان_عطّل` | `tensorfs.varena.api.Plan.deactivate` | دالة |
| `تينسورفس_فارينا_ابي_بلان_فاس` | `tensorfs.varena.api.Plan.phase` | دالة |
| `تينسورفس_فارينا_ابي_بلان_فعّل` | `tensorfs.varena.api.Plan.activate` | دالة |
| `تينسورفس_فارينا_ابي_بلان_قسّم` | `tensorfs.varena.api.Plan.split` | دالة |
| `تينسورفس_فارينا_ابي_بوسي` | `tensorfs.varena.api.Busy` | دالة |
| `تينسورفس_فارينا_ابي_جبو` | `tensorfs.varena.api.Gpu` | دالة |
| `تينسورفس_فارينا_ابي_جبو_إحصاءات` | `tensorfs.varena.api.Gpu.stats` | دالة |
| `تينسورفس_فارينا_ابي_جبو_الوك` | `tensorfs.varena.api.Gpu.alloc` | دالة |
| `تينسورفس_فارينا_ابي_جبو_بلان` | `tensorfs.varena.api.Gpu.plan` | دالة |
| `تينسورفس_فارينا_ابي_جبو_ذاكرة_مؤقتة` | `tensorfs.varena.api.Gpu.cache` | دالة |
| `تينسورفس_فارينا_ابي_جبو_روم` | `tensorfs.varena.api.Gpu.room` | دالة |
| `تينسورفس_فارينا_ابي_جبو_ريجيون` | `tensorfs.varena.api.Gpu.region` | دالة |
| `تينسورفس_فارينا_ابي_جبو_ريجيون_أجزاء` | `tensorfs.varena.api.Gpu.region_parts` | دالة |
| `تينسورفس_فارينا_ابي_جبو_قسّم_سيليكت` | `tensorfs.varena.api.Gpu.split_select` | دالة |
| `تينسورفس_فارينا_ابي_جبو_وس` | `tensorfs.varena.api.Gpu.use` | دالة |
| `تينسورفس_فارينا_ابي_خطأ` | `tensorfs.varena.api.Error` | دالة |
| `تينسورفس_فارينا_ابي_ذاكرة_مؤقتة` | `tensorfs.varena.api.Cache` | دالة |
| `تينسورفس_فارينا_ابي_ذاكرة_مؤقتة_أغلق` | `tensorfs.varena.api.Cache.close` | دالة |
| `تينسورفس_فارينا_ابي_ذاكرة_مؤقتة_عرض` | `tensorfs.varena.api.CacheView` | دالة |
| `تينسورفس_فارينا_ابي_ذاكرة_مؤقتة_عرض_ريليس` | `tensorfs.varena.api.CacheView.release` | دالة |
| `تينسورفس_فارينا_ابي_ذاكرة_مؤقتة_عرض_معلومات` | `tensorfs.varena.api.CacheView.info` | دالة |
| `تينسورفس_فارينا_ابي_ذاكرة_مؤقتة_كوميت` | `tensorfs.varena.api.Cache.commit` | دالة |
| `تينسورفس_فارينا_ابي_ريتيريمينت_إحصاءات` | `tensorfs.varena.api.retirement_stats` | دالة |
| `تينسورفس_فارينا_ابي_ريجيون` | `tensorfs.varena.api.Region` | دالة |
| `تينسورفس_فارينا_ابي_ريجيون_تينسور` | `tensorfs.varena.api.Region.tensor` | دالة |
| `تينسورفس_فارينا_ابي_ريجيون_ضبط_بريوريتي` | `tensorfs.varena.api.Region.set_priority` | دالة |
| `تينسورفس_فارينا_ابي_ساورك_خطأ` | `tensorfs.varena.api.SourceError` | دالة |
| `تينسورفس_فارينا_ابي_فاولت` | `tensorfs.varena.api.Fault` | دالة |
| `تينسورفس_فارينا_ابي_قسّم` | `tensorfs.varena.api.Split` | دالة |
| `تينسورفس_فارينا_ابي_قسّم_سيليكتيون` | `tensorfs.varena.api.SplitSelection` | دالة |
| `تينسورفس_فارينا_ابي_كابتورينج` | `tensorfs.varena.api.Capturing` | دالة |
| `تينسورفس_فارينا_ابي_كور_يدينتيتي` | `tensorfs.varena.api.core_identity` | دالة |
| `تينسورفس_فارينا_ابي_وس` | `tensorfs.varena.api.Use` | دالة |
| `تينسورفس_فارينا_ابي_وس_انتظار_ريدي` | `tensorfs.varena.api.Use.wait_ready` | دالة |
| `تينسورفس_فارينا_ابي_وس_بتر` | `tensorfs.varena.api.Use.ptr` | دالة |
| `تينسورفس_فارينا_ابي_وس_تينسور` | `tensorfs.varena.api.Use.tensor` | دالة |
| `تينسورفس_فارينا_ابي_ونسوبورتيد` | `tensorfs.varena.api.Unsupported` | دالة |
| `تينسورفس_فارينا_ابي_يكسهاوستيد` | `tensorfs.varena.api.Exhausted` | دالة |
| `تينسورفس_فارينا_ابي_ينفاليد` | `tensorfs.varena.api.Invalid` | دالة |
| `تينسورفس_فارينا_تورتش_إحصاءات` | `tensorfs.varena.torch.stats` | دالة |
| `تينسورفس_فارينا_تورتش_باس_مارك` | `tensorfs.varena.torch.pass_mark` | دالة |
| `تينسورفس_فارينا_تورتش_بريبار_بول` | `tensorfs.varena.torch.prepare_pool` | دالة |
| `تينسورفس_فارينا_تورتش_بول_أغلق` | `tensorfs.varena.torch.pool_close` | دالة |
| `تينسورفس_فارينا_تورتش_بول_بايتات` | `tensorfs.varena.torch.pool_bytes` | دالة |
| `تينسورفس_فارينا_تورتش_بول_سكراتش` | `tensorfs.varena.torch.pool_scratch` | دالة |
| `تينسورفس_فارينا_تورتش_بول_شورت` | `tensorfs.varena.torch.pool_short` | دالة |
| `تينسورفس_فارينا_تورتش_تشيك_كاونتس` | `tensorfs.varena.torch.check_counts` | دالة |
| `تينسورفس_فارينا_تورتش_تشيكس` | `tensorfs.varena.torch.checks` | دالة |
| `تينسورفس_فارينا_تورتش_جراف` | `tensorfs.varena.torch.graph` | دالة |
| `تينسورفس_فارينا_تورتش_روم` | `tensorfs.varena.torch.room` | دالة |
| `تينسورفس_فارينا_تورتش_ريبلي` | `tensorfs.varena.torch.replay` | دالة |
| `تينسورفس_فارينا_تورتش_ريبلي_ديفيرس` | `tensorfs.varena.torch.replay_differs` | دالة |
| `تينسورفس_فارينا_تورتش_ريبلي_سكوب` | `tensorfs.varena.torch.replay_scope` | دالة |
| `تينسورفس_فارينا_تورتش_ريتير_تدفق` | `tensorfs.varena.torch.retire_stream` | دالة |
| `تينسورفس_فارينا_تورتش_ريسيت_بيك` | `tensorfs.varena.torch.reset_peak` | دالة |
| `تينسورفس_فارينا_تورتش_ريفوسال` | `tensorfs.varena.torch.refusal` | دالة |
| `تينسورفس_فارينا_تورتش_ريكورد_بول_تدفق` | `tensorfs.varena.torch.record_pool_stream` | دالة |
| `تينسورفس_فارينا_تورتش_سيت_يد` | `tensorfs.varena.torch.site_id` | دالة |
| `تينسورفس_فارينا_تورتش_ضبط_حد` | `tensorfs.varena.torch.set_limit` | دالة |
| `تينسورفس_فارينا_تورتش_ضبط_سيت` | `tensorfs.varena.torch.set_site` | دالة |
| `تينسورفس_فارينا_تورتش_فاس_فورجيت` | `tensorfs.varena.torch.phase_forget` | دالة |
| `تينسورفس_فارينا_تورتش_فاس_ليف` | `tensorfs.varena.torch.phase_leave` | دالة |
| `تينسورفس_فارينا_تورتش_فاس_ينتير` | `tensorfs.varena.torch.phase_enter` | دالة |
| `تينسورفس_فارينا_تورتش_فاس_ينفاليدات` | `tensorfs.varena.torch.phase_invalidate` | دالة |
| `تينسورفس_فارينا_تورتش_قسّم_بداية` | `tensorfs.varena.torch.split_begin` | دالة |
| `تينسورفس_فارينا_تورتش_قسّم_ريفوسيد` | `tensorfs.varena.torch.split_refused` | دالة |
| `تينسورفس_فارينا_تورتش_قسّم_سيليكت` | `tensorfs.varena.torch.split_select` | دالة |
| `تينسورفس_فارينا_تورتش_قسّم_كونتيكست` | `tensorfs.varena.torch.split_context` | دالة |
| `تينسورفس_فارينا_تورتش_قسّم_نهاية` | `tensorfs.varena.torch.split_end` | دالة |
| `تينسورفس_فارينا_تورتش_كابتور_كومبليت` | `tensorfs.varena.torch.capture_complete` | دالة |
| `تينسورفس_فارينا_تورتش_كانسيل_بريباراتيون` | `tensorfs.varena.torch.cancel_preparation` | دالة |
| `تينسورفس_فارينا_تورتش_وفلود` | `tensorfs.varena.torch.offload` | دالة |
| `تينسورفس_فارينا_تورتش_ومس` | `tensorfs.varena.torch.ooms` | دالة |
| `تينسورفس_فارينا_تورتش_ونيت_بايتات` | `tensorfs.varena.torch.unit_bytes` | دالة |
| `تينسورفس_فارينا_تورتش_يسكابيس_خذ` | `tensorfs.varena.torch.escapes_take` | دالة |
| `تينسورفس_فارينا_تورتش_يكستيرنال_رد_نداء` | `tensorfs.varena.torch.external_callback` | دالة |
| `تينسورفس_فارينا_تورتش_ينستال` | `tensorfs.varena.torch.install` | دالة |
| `تينسورفس_فارينا_تورتش_ينيتياليز` | `tensorfs.varena.torch.initialize` | دالة |
| `تينسورفس_فارينا_ساورسيس_دتيب_ديسكريبتور` | `tensorfs.varena.sources.dtype_descriptor` | دالة |
| `تينسورفس_فارينا_ساورسيس_ساورك` | `tensorfs.varena.sources.Source` | دالة |
| `تينسورفس_فارينا_ساورسيس_ساورك_فروم_بوفير` | `tensorfs.varena.sources.Source.from_buffer` | دالة |
| `تينسورفس_فارينا_ساورسيس_ساورك_فروم_تينسور` | `tensorfs.varena.sources.Source.from_tensor` | دالة |
| `تينسورفس_فارينا_ساورسيس_نورماليز_دتيب` | `tensorfs.varena.sources.normalize_dtype` | دالة |
| `تينسورفس_فورمات_خطأ` | `tensorfs.FormatError` | دالة |
| `تينسورفس_فيريفيكاتيون_ريبورت` | `tensorfs.VerificationReport` | دالة |
| `تينسورفس_كلاس_ريف` | `tensorfs.ClassRef` | دالة |
| `تينسورفس_كومبونينت` | `tensorfs.Component` | دالة |
| `تينسورفس_كومبونينت_اسيت` | `tensorfs.Component.asset` | دالة |
| `تينسورفس_كومبونينت_يكسبورت_فيليس` | `tensorfs.Component.export_files` | دالة |
| `تينسورفس_كونفليكت_خطأ` | `tensorfs.ConflictError` | دالة |
| `تينسورفس_كونفيرسيون_كونترول` | `tensorfs.ConversionControl` | دالة |
| `تينسورفس_كونفيرسيون_كونترول_بروجريس` | `tensorfs.ConversionControl.progress` | دالة |
| `تينسورفس_كونفيرسيون_كونترول_كانسيل` | `tensorfs.ConversionControl.cancel` | دالة |
| `تينسورفس_نوت_فاوند_خطأ` | `tensorfs.NotFoundError` | دالة |
| `تينسورفس_نيتورك_خطأ` | `tensorfs.NetworkError` | دالة |
| `تينسورفس_ونسوبورتيد_خطأ` | `tensorfs.UnsupportedError` | دالة |
| `تينسورفس_ونكنون_ستشيم_خطأ` | `tensorfs.UnknownSchemeError` | دالة |
| `تينسورفس_يكسيكوتور_استدعاء_بروجريس` | `tensorfs.executor.CallProgress` | دالة |
| `تينسورفس_يكسيكوتور_استدعاء_بروجريس_جسون` | `tensorfs.executor.CallProgress.json` | دالة |
| `تينسورفس_يكسيكوتور_استدعاء_بروجريس_ريبلاك` | `tensorfs.executor.CallProgress.replace` | دالة |
| `تينسورفس_يكسيكوتور_استدعاء_ينتيرفاك` | `tensorfs.executor.CallInterface` | دالة |
| `تينسورفس_يكسيكوتور_استدعاء_ينتيرفاك_جسون` | `tensorfs.executor.CallInterface.json` | دالة |
| `تينسورفس_يكسيكوتور_استدعاء_ينتيرفاك_ريبلاك` | `tensorfs.executor.CallInterface.replace` | دالة |
| `تينسورفس_يكسيكوتور_انسوير` | `tensorfs.executor.Answer` | دالة |
| `تينسورفس_يكسيكوتور_انسوير_جسون` | `tensorfs.executor.Answer.json` | دالة |
| `تينسورفس_يكسيكوتور_انسوير_ريبلاك` | `tensorfs.executor.Answer.replace` | دالة |
| `تينسورفس_يكسيكوتور_بدء` | `tensorfs.executor.Start` | دالة |
| `تينسورفس_يكسيكوتور_بدء_جسون` | `tensorfs.executor.Start.json` | دالة |
| `تينسورفس_يكسيكوتور_بدء_ريبلاك` | `tensorfs.executor.Start.replace` | دالة |
| `تينسورفس_يكسيكوتور_بريبار_ريكويست` | `tensorfs.executor.PrepareRequest` | دالة |
| `تينسورفس_يكسيكوتور_بريبار_ريكويست_جسون` | `tensorfs.executor.PrepareRequest.json` | دالة |
| `تينسورفس_يكسيكوتور_بريبار_ريكويست_ريبلاك` | `tensorfs.executor.PrepareRequest.replace` | دالة |
| `تينسورفس_يكسيكوتور_بريفيو` | `tensorfs.executor.Preview` | دالة |
| `تينسورفس_يكسيكوتور_بريفيو_جسون` | `tensorfs.executor.Preview.json` | دالة |
| `تينسورفس_يكسيكوتور_بريفيو_ريبلاك` | `tensorfs.executor.Preview.replace` | دالة |
| `تينسورفس_يكسيكوتور_بوبليش` | `tensorfs.executor.Publish` | دالة |
| `تينسورفس_يكسيكوتور_بوبليش_جزء` | `tensorfs.executor.PublishPart` | دالة |
| `تينسورفس_يكسيكوتور_بوبليش_جزء_جسون` | `tensorfs.executor.PublishPart.json` | دالة |
| `تينسورفس_يكسيكوتور_بوبليش_جزء_ريبلاك` | `tensorfs.executor.PublishPart.replace` | دالة |
| `تينسورفس_يكسيكوتور_بوبليش_جسون` | `tensorfs.executor.Publish.json` | دالة |
| `تينسورفس_يكسيكوتور_بوبليش_ريبلاك` | `tensorfs.executor.Publish.replace` | دالة |
| `تينسورفس_يكسيكوتور_بيت_جرانت` | `tensorfs.executor.ByteGrant` | دالة |
| `تينسورفس_يكسيكوتور_بيت_جرانت_جسون` | `tensorfs.executor.ByteGrant.json` | دالة |
| `تينسورفس_يكسيكوتور_بيت_جرانت_ريبلاك` | `tensorfs.executor.ByteGrant.replace` | دالة |
| `تينسورفس_يكسيكوتور_بيندينج` | `tensorfs.executor.Binding` | دالة |
| `تينسورفس_يكسيكوتور_بيندينج_جسون` | `tensorfs.executor.Binding.json` | دالة |
| `تينسورفس_يكسيكوتور_بيندينج_ريبلاك` | `tensorfs.executor.Binding.replace` | دالة |
| `تينسورفس_يكسيكوتور_تشيكبوينت_عنصر` | `tensorfs.executor.CheckpointItem` | دالة |
| `تينسورفس_يكسيكوتور_تشيكبوينت_عنصر_جسون` | `tensorfs.executor.CheckpointItem.json` | دالة |
| `تينسورفس_يكسيكوتور_تشيكبوينت_عنصر_ريبلاك` | `tensorfs.executor.CheckpointItem.replace` | دالة |
| `تينسورفس_يكسيكوتور_تشيلد_استدعاء` | `tensorfs.executor.ChildCall` | دالة |
| `تينسورفس_يكسيكوتور_تشيلد_استدعاء_جسون` | `tensorfs.executor.ChildCall.json` | دالة |
| `تينسورفس_يكسيكوتور_تشيلد_استدعاء_ريبلاك` | `tensorfs.executor.ChildCall.replace` | دالة |
| `تينسورفس_يكسيكوتور_تشيلد_بول` | `tensorfs.executor.ChildPoll` | دالة |
| `تينسورفس_يكسيكوتور_تشيلد_بول_جسون` | `tensorfs.executor.ChildPoll.json` | دالة |
| `تينسورفس_يكسيكوتور_تشيلد_بول_ريبلاك` | `tensorfs.executor.ChildPoll.replace` | دالة |
| `تينسورفس_يكسيكوتور_تشيلد_فورجيت` | `tensorfs.executor.ChildForget` | دالة |
| `تينسورفس_يكسيكوتور_تشيلد_فورجيت_جسون` | `tensorfs.executor.ChildForget.json` | دالة |
| `تينسورفس_يكسيكوتور_تشيلد_فورجيت_ريبلاك` | `tensorfs.executor.ChildForget.replace` | دالة |
| `تينسورفس_يكسيكوتور_تشيلد_كانسيل` | `tensorfs.executor.ChildCancel` | دالة |
| `تينسورفس_يكسيكوتور_تشيلد_كانسيل_جسون` | `tensorfs.executor.ChildCancel.json` | دالة |
| `تينسورفس_يكسيكوتور_تشيلد_كانسيل_ريبلاك` | `tensorfs.executor.ChildCancel.replace` | دالة |
| `تينسورفس_يكسيكوتور_تشيلد_يفينتس` | `tensorfs.executor.ChildEvents` | دالة |
| `تينسورفس_يكسيكوتور_تشيلد_يفينتس_جسون` | `tensorfs.executor.ChildEvents.json` | دالة |
| `تينسورفس_يكسيكوتور_تشيلد_يفينتس_ريبلاك` | `tensorfs.executor.ChildEvents.replace` | دالة |
| `تينسورفس_يكسيكوتور_تينسور_FS_خيارات` | `tensorfs.executor.TensorFSOptions` | دالة |
| `تينسورفس_يكسيكوتور_جبو_ريليس` | `tensorfs.executor.GpuRelease` | دالة |
| `تينسورفس_يكسيكوتور_جبو_ريليس_جسون` | `tensorfs.executor.GpuRelease.json` | دالة |
| `تينسورفس_يكسيكوتور_جبو_ريليس_ريبلاك` | `tensorfs.executor.GpuRelease.replace` | دالة |
| `تينسورفس_يكسيكوتور_حمّل` | `tensorfs.executor.Load` | دالة |
| `تينسورفس_يكسيكوتور_حمّل_جسون` | `tensorfs.executor.Load.json` | دالة |
| `تينسورفس_يكسيكوتور_حمّل_ريبلاك` | `tensorfs.executor.Load.replace` | دالة |
| `تينسورفس_يكسيكوتور_ديسبلي_باك` | `tensorfs.executor.DisplayPace` | دالة |
| `تينسورفس_يكسيكوتور_ريليس` | `tensorfs.executor.Release` | دالة |
| `تينسورفس_يكسيكوتور_ريليس_جسون` | `tensorfs.executor.Release.json` | دالة |
| `تينسورفس_يكسيكوتور_ريليس_ريبلاك` | `tensorfs.executor.Release.replace` | دالة |
| `تينسورفس_يكسيكوتور_سافيد_ملف` | `tensorfs.executor.SavedFile` | دالة |
| `تينسورفس_يكسيكوتور_سافيد_ملف_جسون` | `tensorfs.executor.SavedFile.json` | دالة |
| `تينسورفس_يكسيكوتور_سافيد_ملف_ريبلاك` | `tensorfs.executor.SavedFile.replace` | دالة |
| `تينسورفس_يكسيكوتور_ستاج_ميمو_ستور` | `tensorfs.executor.StageMemoStore` | دالة |
| `تينسورفس_يكسيكوتور_ستاج_ميمو_ستور_جسون` | `tensorfs.executor.StageMemoStore.json` | دالة |
| `تينسورفس_يكسيكوتور_ستاج_ميمو_ستور_ريبلاك` | `tensorfs.executor.StageMemoStore.replace` | دالة |
| `تينسورفس_يكسيكوتور_ستاج_ميمو_لوكوب` | `tensorfs.executor.StageMemoLookup` | دالة |
| `تينسورفس_يكسيكوتور_ستاج_ميمو_لوكوب_جسون` | `tensorfs.executor.StageMemoLookup.json` | دالة |
| `تينسورفس_يكسيكوتور_ستاج_ميمو_لوكوب_ريبلاك` | `tensorfs.executor.StageMemoLookup.replace` | دالة |
| `تينسورفس_يكسيكوتور_طبّق` | `tensorfs.executor.Map` | دالة |
| `تينسورفس_يكسيكوتور_طبّق_جسون` | `tensorfs.executor.Map.json` | دالة |
| `تينسورفس_يكسيكوتور_طبّق_ريبلاك` | `tensorfs.executor.Map.replace` | دالة |
| `تينسورفس_يكسيكوتور_عرض` | `tensorfs.executor.View` | دالة |
| `تينسورفس_يكسيكوتور_فورك` | `tensorfs.executor.Fork` | دالة |
| `تينسورفس_يكسيكوتور_فورك_جسون` | `tensorfs.executor.Fork.json` | دالة |
| `تينسورفس_يكسيكوتور_فورك_ريبلاك` | `tensorfs.executor.Fork.replace` | دالة |
| `تينسورفس_يكسيكوتور_كانسيل` | `tensorfs.executor.Cancel` | دالة |
| `تينسورفس_يكسيكوتور_كانسيل_جسون` | `tensorfs.executor.Cancel.json` | دالة |
| `تينسورفس_يكسيكوتور_كانسيل_ريبلاك` | `tensorfs.executor.Cancel.replace` | دالة |
| `تينسورفس_يكسيكوتور_كونستروكتيون` | `tensorfs.executor.Construction` | دالة |
| `تينسورفس_يكسيكوتور_كونستروكتيون_جسون` | `tensorfs.executor.Construction.json` | دالة |
| `تينسورفس_يكسيكوتور_كونستروكتيون_ريبلاك` | `tensorfs.executor.Construction.replace` | دالة |
| `تينسورفس_يكسيكوتور_مالفورميد` | `tensorfs.executor.Malformed` | دالة |
| `تينسورفس_يكسيكوتور_موديل_بريفيتش` | `tensorfs.executor.ModelPrefetch` | دالة |
| `تينسورفس_يكسيكوتور_موديل_بريفيتش_جسون` | `tensorfs.executor.ModelPrefetch.json` | دالة |
| `تينسورفس_يكسيكوتور_موديل_بريفيتش_ريبلاك` | `tensorfs.executor.ModelPrefetch.replace` | دالة |
| `تينسورفس_يكسيكوتور_موديل_نيد` | `tensorfs.executor.ModelNeed` | دالة |
| `تينسورفس_يكسيكوتور_موديل_نيد_جسون` | `tensorfs.executor.ModelNeed.json` | دالة |
| `تينسورفس_يكسيكوتور_موديل_نيد_ريبلاك` | `tensorfs.executor.ModelNeed.replace` | دالة |
| `تينسورفس_يكسيكوتور_ميمو_سيتينجس` | `tensorfs.executor.MemoSettings` | دالة |
| `تينسورفس_يكسيكوتور_ميمو_سيتينجس_جسون` | `tensorfs.executor.MemoSettings.json` | دالة |
| `تينسورفس_يكسيكوتور_ميمو_سيتينجس_ريبلاك` | `tensorfs.executor.MemoSettings.replace` | دالة |
| `تينسورفس_يكسيكوتور_هيلو` | `tensorfs.executor.Hello` | دالة |
| `تينسورفس_يكسيكوتور_ينبوت_ملف` | `tensorfs.executor.InputFile` | دالة |
| `تينسورفس_يكسيكوتور_ينبوت_ملف_جسون` | `tensorfs.executor.InputFile.json` | دالة |
| `تينسورفس_يكسيكوتور_ينبوت_ملف_ريبلاك` | `tensorfs.executor.InputFile.replace` | دالة |
| `تينسورفس_يكسيكوتور_ينبوت_ميتاداتا` | `tensorfs.executor.InputMetadata` | دالة |
| `تينسورفس_يكسيكوتور_ينبوت_ميتاداتا_جسون` | `tensorfs.executor.InputMetadata.json` | دالة |
| `تينسورفس_يكسيكوتور_ينبوت_ميتاداتا_ريبلاك` | `tensorfs.executor.InputMetadata.replace` | دالة |
| `تينسورفس_يكسيكوتور_ينفوك` | `tensorfs.executor.Invoke` | دالة |
| `تينسورفس_يكسيكوتور_ينفوك_جسون` | `tensorfs.executor.Invoke.json` | دالة |
| `تينسورفس_يكسيكوتور_ينفوك_ريبلاك` | `tensorfs.executor.Invoke.replace` | دالة |
| `تينسورفس_ينتيجريتي_خطأ` | `tensorfs.IntegrityError` | دالة |
| `تينسورفس_ينفاليد_خطأ` | `tensorfs.InvalidError` | دالة |
| `تينسورفس_ينكوديد` | `tensorfs.Encoded` | دالة |
| `تينسورفس_ينكودينج` | `tensorfs.Encoding` | دالة |
| `تينسورفس_ابي_TYPE_تشيكينج` | `tensorfs.api.TYPE_CHECKING` | ثابت |
| `تينسورفس_فارينا_ابي_TYPE_تشيكينج` | `tensorfs.varena.api.TYPE_CHECKING` | ثابت |
| `تينسورفس_فارينا_تورتش_TYPE_تشيكينج` | `tensorfs.varena.torch.TYPE_CHECKING` | ثابت |
| `تينسورفس_فارينا_ساورسيس_TYPE_تشيكينج` | `tensorfs.varena.sources.TYPE_CHECKING` | ثابت |
