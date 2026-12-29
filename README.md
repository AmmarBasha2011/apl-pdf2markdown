Last updated: 2026-12-08

# مكتبة pdf2markdown للغة APL

مكتبة pdf2markdown للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `pdf2markdown`.

## التثبيت

```
عمار مكتبة تحميل pdf2markdown
```

أو من داخل مشروعك:

```apl
استورد pdf2markdown
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `pdf2markdown`، فلازم تكون متسطبة:

```
pip install pdf2markdown
```

## الكلمات اللي بتضيفها

**240 عنصراً عربياً** (الدوال: 240، الثوابت: 0).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بدف_2_ماركدون_إعداد_ستشيماس_LLM_بروفيدير_إعداد` | `pdf2markdown.config.schemas.LLMProviderConfig` | دالة |
| `بدف_2_ماركدون_إعداد_ستشيماس_LLM_بروفيدير_إعداد_فاليدات_بروفيدير_فيلدس` | `pdf2markdown.config.schemas.LLMProviderConfig.validate_provider_fields` | دالة |
| `بدف_2_ماركدون_إعداد_ستشيماس_اب_إعداد` | `pdf2markdown.config.schemas.AppConfig` | دالة |
| `بدف_2_ماركدون_إعداد_ستشيماس_اب_إعداد_فاليدات_باثس` | `pdf2markdown.config.schemas.AppConfig.validate_paths` | دالة |
| `بدف_2_ماركدون_إعداد_ستشيماس_اب_إعداد_موديل_فرّغ_فور_ملف` | `pdf2markdown.config.schemas.AppConfig.model_dump_for_file` | دالة |
| `بدف_2_ماركدون_إعداد_ستشيماس_باج_بارسير_إعداد` | `pdf2markdown.config.schemas.PageParserConfig` | دالة |
| `بدف_2_ماركدون_إعداد_ستشيماس_باج_بارسير_إعداد_فاليدات_برومبت_تيمبلات` | `pdf2markdown.config.schemas.PageParserConfig.validate_prompt_template` | دالة |
| `بدف_2_ماركدون_إعداد_ستشيماس_باج_بارسير_إعداد_هاندل_ليجاسي_فيلدس` | `pdf2markdown.config.schemas.PageParserConfig.handle_legacy_fields` | دالة |
| `بدف_2_ماركدون_إعداد_ستشيماس_بيبيلين_إعداد` | `pdf2markdown.config.schemas.PipelineConfig` | دالة |
| `بدف_2_ماركدون_إعداد_ستشيماس_بيبيلين_إعداد_فاليدات_دوكومينت_وركيرس` | `pdf2markdown.config.schemas.PipelineConfig.validate_document_workers` | دالة |
| `بدف_2_ماركدون_إعداد_ستشيماس_دوكومينت_بارسير_إعداد` | `pdf2markdown.config.schemas.DocumentParserConfig` | دالة |
| `بدف_2_ماركدون_إعداد_ستشيماس_دوكومينت_بارسير_إعداد_فاليدات_ذاكرة_مؤقتة_دير` | `pdf2markdown.config.schemas.DocumentParserConfig.validate_cache_dir` | دالة |
| `بدف_2_ماركدون_إعداد_ستشيماس_ذاكرة_مؤقتة_إعداد` | `pdf2markdown.config.schemas.CacheConfig` | دالة |
| `بدف_2_ماركدون_إعداد_ستشيماس_ذاكرة_مؤقتة_إعداد_فاليدات_ذاكرة_مؤقتة_دير` | `pdf2markdown.config.schemas.CacheConfig.validate_cache_dir` | دالة |
| `بدف_2_ماركدون_إعداد_ستشيماس_ريبيتيتيون_فاليداتور_إعداد` | `pdf2markdown.config.schemas.RepetitionValidatorConfig` | دالة |
| `بدف_2_ماركدون_إعداد_ستشيماس_فاليداتيون_إعداد` | `pdf2markdown.config.schemas.ValidationConfig` | دالة |
| `بدف_2_ماركدون_إعداد_ستشيماس_كويوي_إعداد` | `pdf2markdown.config.schemas.QueueConfig` | دالة |
| `بدف_2_ماركدون_إعداد_ستشيماس_ماركدون_فاليداتور_إعداد` | `pdf2markdown.config.schemas.MarkdownValidatorConfig` | دالة |
| `بدف_2_ماركدون_إعداد_سيتينجس_حمّل_سيتينجس` | `pdf2markdown.config.settings.load_settings` | دالة |
| `بدف_2_ماركدون_إعداد_سيتينجس_سيتينجس` | `pdf2markdown.config.settings.Settings` | دالة |
| `بدف_2_ماركدون_إعداد_سيتينجس_سيتينجس_جلب_باج_بارسير_إعداد` | `pdf2markdown.config.settings.Settings.get_page_parser_config` | دالة |
| `بدف_2_ماركدون_إعداد_سيتينجس_سيتينجس_جلب_بيبيلين_إعداد` | `pdf2markdown.config.settings.Settings.get_pipeline_config` | دالة |
| `بدف_2_ماركدون_إعداد_سيتينجس_سيتينجس_جلب_دوكومينت_بارسير_إعداد` | `pdf2markdown.config.settings.Settings.get_document_parser_config` | دالة |
| `بدف_2_ماركدون_إعداد_سيتينجس_سيتينجس_ساف` | `pdf2markdown.config.settings.Settings.save` | دالة |
| `بدف_2_ماركدون_إعداد_سيتينجس_سيتينجس_فاليدات` | `pdf2markdown.config.settings.Settings.validate` | دالة |
| `بدف_2_ماركدون_ابي_أنواع_باج_نتيجة` | `pdf2markdown.api.types.PageResult` | دالة |
| `بدف_2_ماركدون_ابي_أنواع_دوكومينت_نتيجة` | `pdf2markdown.api.types.DocumentResult` | دالة |
| `بدف_2_ماركدون_ابي_أنواع_دوكومينت_نتيجة_إلى_ماركدون` | `pdf2markdown.api.types.DocumentResult.to_markdown` | دالة |
| `بدف_2_ماركدون_ابي_أنواع_دوكومينت_نتيجة_ساف` | `pdf2markdown.api.types.DocumentResult.save` | دالة |
| `بدف_2_ماركدون_ابي_أنواع_كونفيرسيون_ستاتوس` | `pdf2markdown.api.types.ConversionStatus` | دالة |
| `بدف_2_ماركدون_ابي_إعداد_إعداد` | `pdf2markdown.api.config.Config` | دالة |
| `بدف_2_ماركدون_ابي_إعداد_إعداد_إلى_قاموس` | `pdf2markdown.api.config.Config.to_dict` | دالة |
| `بدف_2_ماركدون_ابي_إعداد_إعداد_افتراضي` | `pdf2markdown.api.config.Config.default` | دالة |
| `بدف_2_ماركدون_ابي_إعداد_إعداد_بويلدير` | `pdf2markdown.api.config.Config.builder` | دالة |
| `بدف_2_ماركدون_ابي_إعداد_إعداد_بويلدير_2` | `pdf2markdown.api.config.ConfigBuilder` | دالة |
| `بدف_2_ماركدون_ابي_إعداد_إعداد_بويلدير_بويلد` | `pdf2markdown.api.config.ConfigBuilder.build` | دالة |
| `بدف_2_ماركدون_ابي_إعداد_إعداد_بويلدير_ميرج` | `pdf2markdown.api.config.ConfigBuilder.merge` | دالة |
| `بدف_2_ماركدون_ابي_إعداد_إعداد_بويلدير_ويث_اوتبوت_دير` | `pdf2markdown.api.config.ConfigBuilder.with_output_dir` | دالة |
| `بدف_2_ماركدون_ابي_إعداد_إعداد_بويلدير_ويث_باج_سيباراتور` | `pdf2markdown.api.config.ConfigBuilder.with_page_separator` | دالة |
| `بدف_2_ماركدون_ابي_إعداد_إعداد_بويلدير_ويث_باج_وركيرس` | `pdf2markdown.api.config.ConfigBuilder.with_page_workers` | دالة |
| `بدف_2_ماركدون_ابي_إعداد_إعداد_بويلدير_ويث_بروجريس` | `pdf2markdown.api.config.ConfigBuilder.with_progress` | دالة |
| `بدف_2_ماركدون_ابي_إعداد_إعداد_بويلدير_ويث_ترانسفورميرس` | `pdf2markdown.api.config.ConfigBuilder.with_transformers` | دالة |
| `بدف_2_ماركدون_ابي_إعداد_إعداد_بويلدير_ويث_ذاكرة_مؤقتة_دير` | `pdf2markdown.api.config.ConfigBuilder.with_cache_dir` | دالة |
| `بدف_2_ماركدون_ابي_إعداد_إعداد_بويلدير_ويث_ريسولوتيون` | `pdf2markdown.api.config.ConfigBuilder.with_resolution` | دالة |
| `بدف_2_ماركدون_ابي_إعداد_إعداد_بويلدير_ويث_سجل_ليفيل` | `pdf2markdown.api.config.ConfigBuilder.with_log_level` | دالة |
| `بدف_2_ماركدون_ابي_إعداد_إعداد_بويلدير_ويث_فاليداتورس` | `pdf2markdown.api.config.ConfigBuilder.with_validators` | دالة |
| `بدف_2_ماركدون_ابي_إعداد_إعداد_بويلدير_ويث_فاليداتيون_كوريكتيون` | `pdf2markdown.api.config.ConfigBuilder.with_validation_correction` | دالة |
| `بدف_2_ماركدون_ابي_إعداد_إعداد_بويلدير_ويث_لم_بروفيدير` | `pdf2markdown.api.config.ConfigBuilder.with_llm_provider` | دالة |
| `بدف_2_ماركدون_ابي_إعداد_إعداد_بويلدير_ويث_وبيني` | `pdf2markdown.api.config.ConfigBuilder.with_openai` | دالة |
| `بدف_2_ماركدون_ابي_إعداد_إعداد_جلب` | `pdf2markdown.api.config.Config.get` | دالة |
| `بدف_2_ماركدون_ابي_إعداد_إعداد_فروم_قاموس` | `pdf2markdown.api.config.Config.from_dict` | دالة |
| `بدف_2_ماركدون_ابي_إعداد_إعداد_فروم_يامل` | `pdf2markdown.api.config.Config.from_yaml` | دالة |
| `بدف_2_ماركدون_ابي_كونفيرتير_PDF_كونفيرتير` | `pdf2markdown.api.converter.PDFConverter` | دالة |
| `بدف_2_ماركدون_ابي_كونفيرتير_PDF_كونفيرتير_بروسيس_باتش` | `pdf2markdown.api.converter.PDFConverter.process_batch` | دالة |
| `بدف_2_ماركدون_ابي_كونفيرتير_PDF_كونفيرتير_تدفق_باجيس` | `pdf2markdown.api.converter.PDFConverter.stream_pages` | دالة |
| `بدف_2_ماركدون_ابي_كونفيرتير_PDF_كونفيرتير_كلينوب` | `pdf2markdown.api.converter.PDFConverter.cleanup` | دالة |
| `بدف_2_ماركدون_ابي_كونفيرتير_PDF_كونفيرتير_كونفيرت` | `pdf2markdown.api.converter.PDFConverter.convert` | دالة |
| `بدف_2_ماركدون_ابي_كونفيرتير_PDF_كونفيرتير_كونفيرت_تزامن` | `pdf2markdown.api.converter.PDFConverter.convert_sync` | دالة |
| `بدف_2_ماركدون_ابي_يكسيبتيونس_LLM_خطأ` | `pdf2markdown.api.exceptions.LLMError` | دالة |
| `بدف_2_ماركدون_ابي_يكسيبتيونس_PDF_كونفيرسيون_خطأ` | `pdf2markdown.api.exceptions.PDFConversionError` | دالة |
| `بدف_2_ماركدون_ابي_يكسيبتيونس_بارسينج_خطأ` | `pdf2markdown.api.exceptions.ParsingError` | دالة |
| `بدف_2_ماركدون_ابي_يكسيبتيونس_فاليداتيون_خطأ` | `pdf2markdown.api.exceptions.ValidationError` | دالة |
| `بدف_2_ماركدون_ابي_يكسيبتيونس_كونفيجوراتيون_خطأ` | `pdf2markdown.api.exceptions.ConfigurationError` | دالة |
| `بدف_2_ماركدون_بارسيرس_باج_سيمبل_لم_سيمبل_LLM_باج_بارسير` | `pdf2markdown.parsers.page.simple_llm.SimpleLLMPageParser` | دالة |
| `بدف_2_ماركدون_بارسيرس_باج_سيمبل_لم_سيمبل_LLM_باج_بارسير_بارس` | `pdf2markdown.parsers.page.simple_llm.SimpleLLMPageParser.parse` | دالة |
| `بدف_2_ماركدون_بارسيرس_باج_سيمبل_لم_سيمبل_LLM_باج_بارسير_ضبط_ذاكرة_مؤقتة_ماناجير` | `pdf2markdown.parsers.page.simple_llm.SimpleLLMPageParser.set_cache_manager` | دالة |
| `بدف_2_ماركدون_بارسيرس_باج_سيمبل_لم_سيمبل_LLM_باج_بارسير_كلينوب` | `pdf2markdown.parsers.page.simple_llm.SimpleLLMPageParser.cleanup` | دالة |
| `بدف_2_ماركدون_بارسيرس_دوكومينت_سيمبل_سيمبل_دوكومينت_بارسير` | `pdf2markdown.parsers.document.simple.SimpleDocumentParser` | دالة |
| `بدف_2_ماركدون_بارسيرس_دوكومينت_سيمبل_سيمبل_دوكومينت_بارسير_بارس` | `pdf2markdown.parsers.document.simple.SimpleDocumentParser.parse` | دالة |
| `بدف_2_ماركدون_بارسيرس_دوكومينت_سيمبل_سيمبل_دوكومينت_بارسير_بارس_باج` | `pdf2markdown.parsers.document.simple.SimpleDocumentParser.parse_page` | دالة |
| `بدف_2_ماركدون_بارسيرس_دوكومينت_سيمبل_سيمبل_دوكومينت_بارسير_فاليدات_دوكومينت` | `pdf2markdown.parsers.document.simple.SimpleDocumentParser.validate_document` | دالة |
| `بدف_2_ماركدون_بارسيرس_دوكومينت_سيمبل_سيمبل_دوكومينت_بارسير_كلينوب` | `pdf2markdown.parsers.document.simple.SimpleDocumentParser.cleanup` | دالة |
| `بدف_2_ماركدون_بيبيلين_بروجريس_بروجريس_تراكير` | `pdf2markdown.pipeline.progress.ProgressTracker` | دالة |
| `بدف_2_ماركدون_بيبيلين_بروجريس_بروجريس_تراكير_أغلق` | `pdf2markdown.pipeline.progress.ProgressTracker.close` | دالة |
| `بدف_2_ماركدون_بيبيلين_بروجريس_بروجريس_تراكير_أغلق_باج_بروجريس` | `pdf2markdown.pipeline.progress.ProgressTracker.close_page_progress` | دالة |
| `بدف_2_ماركدون_بيبيلين_بروجريس_بروجريس_تراكير_بدء_باج_بروسيسينج` | `pdf2markdown.pipeline.progress.ProgressTracker.start_page_processing` | دالة |
| `بدف_2_ماركدون_بيبيلين_بروجريس_بروجريس_تراكير_بدء_دوكومينت_بروسيسينج` | `pdf2markdown.pipeline.progress.ProgressTracker.start_document_processing` | دالة |
| `بدف_2_ماركدون_بيبيلين_بروجريس_بروجريس_تراكير_جلب_إحصاءات` | `pdf2markdown.pipeline.progress.ProgressTracker.get_stats` | دالة |
| `بدف_2_ماركدون_بيبيلين_بروجريس_بروجريس_تراكير_حدّث_باج_بروجريس` | `pdf2markdown.pipeline.progress.ProgressTracker.update_page_progress` | دالة |
| `بدف_2_ماركدون_بيبيلين_بروجريس_بروجريس_تراكير_حدّث_دوكومينت_بروجريس` | `pdf2markdown.pipeline.progress.ProgressTracker.update_document_progress` | دالة |
| `بدف_2_ماركدون_بيبيلين_بروجريس_بروجريس_تراكير_ضبط_باج_ديسكريبتيون` | `pdf2markdown.pipeline.progress.ProgressTracker.set_page_description` | دالة |
| `بدف_2_ماركدون_بيبيلين_بروجريس_بروجريس_تراكير_ضبط_دوكومينت_ديسكريبتيون` | `pdf2markdown.pipeline.progress.ProgressTracker.set_document_description` | دالة |
| `بدف_2_ماركدون_بيبيلين_جلوبال_ماناجير_جلوبال_بيبيلين_ماناجير` | `pdf2markdown.pipeline.global_manager.GlobalPipelineManager` | دالة |
| `بدف_2_ماركدون_بيبيلين_جلوبال_ماناجير_جلوبال_بيبيلين_ماناجير_بروسيس_دوكومينت` | `pdf2markdown.pipeline.global_manager.GlobalPipelineManager.process_document` | دالة |
| `بدف_2_ماركدون_بيبيلين_جلوبال_ماناجير_جلوبال_بيبيلين_ماناجير_بروسيس_دوكومينتس_باتش` | `pdf2markdown.pipeline.global_manager.GlobalPipelineManager.process_documents_batch` | دالة |
| `بدف_2_ماركدون_بيبيلين_جلوبال_ماناجير_جلوبال_بيبيلين_ماناجير_جلب_ستاتوس` | `pdf2markdown.pipeline.global_manager.GlobalPipelineManager.get_status` | دالة |
| `بدف_2_ماركدون_بيبيلين_جلوبال_ماناجير_جلوبال_بيبيلين_ماناجير_كلينوب` | `pdf2markdown.pipeline.global_manager.GlobalPipelineManager.cleanup` | دالة |
| `بدف_2_ماركدون_بيبيلين_كورديناتور_بيبيلين_كورديناتور` | `pdf2markdown.pipeline.coordinator.PipelineCoordinator` | دالة |
| `بدف_2_ماركدون_بيبيلين_كورديناتور_بيبيلين_كورديناتور_بروسيس` | `pdf2markdown.pipeline.coordinator.PipelineCoordinator.process` | دالة |
| `بدف_2_ماركدون_بيبيلين_كورديناتور_بيبيلين_كورديناتور_جلب_ستاتوس` | `pdf2markdown.pipeline.coordinator.PipelineCoordinator.get_status` | دالة |
| `بدف_2_ماركدون_بيبيلين_كورديناتور_بيبيلين_كورديناتور_كانسيل` | `pdf2markdown.pipeline.coordinator.PipelineCoordinator.cancel` | دالة |
| `بدف_2_ماركدون_بيبيلين_كويوي_ماناجير_كويوي_بريوريتي` | `pdf2markdown.pipeline.queue_manager.QueuePriority` | دالة |
| `بدف_2_ماركدون_بيبيلين_كويوي_ماناجير_كويوي_عنصر` | `pdf2markdown.pipeline.queue_manager.QueueItem` | دالة |
| `بدف_2_ماركدون_بيبيلين_كويوي_ماناجير_كويوي_ماناجير` | `pdf2markdown.pipeline.queue_manager.QueueManager` | دالة |
| `بدف_2_ماركدون_بيبيلين_كويوي_ماناجير_كويوي_ماناجير_أضف_اوتبوت` | `pdf2markdown.pipeline.queue_manager.QueueManager.add_output` | دالة |
| `بدف_2_ماركدون_بيبيلين_كويوي_ماناجير_كويوي_ماناجير_أضف_باج` | `pdf2markdown.pipeline.queue_manager.QueueManager.add_page` | دالة |
| `بدف_2_ماركدون_بيبيلين_كويوي_ماناجير_كويوي_ماناجير_أضف_خطأ` | `pdf2markdown.pipeline.queue_manager.QueueManager.add_error` | دالة |
| `بدف_2_ماركدون_بيبيلين_كويوي_ماناجير_كويوي_ماناجير_أضف_دوكومينت` | `pdf2markdown.pipeline.queue_manager.QueueManager.add_document` | دالة |
| `بدف_2_ماركدون_بيبيلين_كويوي_ماناجير_كويوي_ماناجير_جلب_إحصاءات` | `pdf2markdown.pipeline.queue_manager.QueueManager.get_stats` | دالة |
| `بدف_2_ماركدون_بيبيلين_كويوي_ماناجير_كويوي_ماناجير_جلب_التالي_اوتبوت` | `pdf2markdown.pipeline.queue_manager.QueueManager.get_next_output` | دالة |
| `بدف_2_ماركدون_بيبيلين_كويوي_ماناجير_كويوي_ماناجير_جلب_التالي_باج` | `pdf2markdown.pipeline.queue_manager.QueueManager.get_next_page` | دالة |
| `بدف_2_ماركدون_بيبيلين_كويوي_ماناجير_كويوي_ماناجير_جلب_التالي_خطأ` | `pdf2markdown.pipeline.queue_manager.QueueManager.get_next_error` | دالة |
| `بدف_2_ماركدون_بيبيلين_كويوي_ماناجير_كويوي_ماناجير_جلب_التالي_دوكومينت` | `pdf2markdown.pipeline.queue_manager.QueueManager.get_next_document` | دالة |
| `بدف_2_ماركدون_بيبيلين_كويوي_ماناجير_كويوي_ماناجير_ريكويوي_باج` | `pdf2markdown.pipeline.queue_manager.QueueManager.requeue_page` | دالة |
| `بدف_2_ماركدون_بيبيلين_كويوي_ماناجير_كويوي_ماناجير_ريكويوي_دوكومينت` | `pdf2markdown.pipeline.queue_manager.QueueManager.requeue_document` | دالة |
| `بدف_2_ماركدون_بيبيلين_كويوي_ماناجير_كويوي_ماناجير_هل_يمبتي` | `pdf2markdown.pipeline.queue_manager.QueueManager.is_empty` | دالة |
| `بدف_2_ماركدون_بيبيلين_وركير_اوتبوت_وركير` | `pdf2markdown.pipeline.worker.OutputWorker` | دالة |
| `بدف_2_ماركدون_بيبيلين_وركير_اوتبوت_وركير_بروسيس_تاسك` | `pdf2markdown.pipeline.worker.OutputWorker.process_task` | دالة |
| `بدف_2_ماركدون_بيبيلين_وركير_باج_وركير` | `pdf2markdown.pipeline.worker.PageWorker` | دالة |
| `بدف_2_ماركدون_بيبيلين_وركير_باج_وركير_بروسيس_تاسك` | `pdf2markdown.pipeline.worker.PageWorker.process_task` | دالة |
| `بدف_2_ماركدون_بيبيلين_وركير_دوكومينت_وركير` | `pdf2markdown.pipeline.worker.DocumentWorker` | دالة |
| `بدف_2_ماركدون_بيبيلين_وركير_دوكومينت_وركير_بروسيس_تاسك` | `pdf2markdown.pipeline.worker.DocumentWorker.process_task` | دالة |
| `بدف_2_ماركدون_بيبيلين_وركير_وركير` | `pdf2markdown.pipeline.worker.Worker` | دالة |
| `بدف_2_ماركدون_بيبيلين_وركير_وركير_إيقاف` | `pdf2markdown.pipeline.worker.Worker.stop` | دالة |
| `بدف_2_ماركدون_بيبيلين_وركير_وركير_بروسيس_تاسك` | `pdf2markdown.pipeline.worker.Worker.process_task` | دالة |
| `بدف_2_ماركدون_بيبيلين_وركير_وركير_شغّل` | `pdf2markdown.pipeline.worker.Worker.run` | دالة |
| `بدف_2_ماركدون_بيبيلين_وركير_وركير_نوع` | `pdf2markdown.pipeline.worker.WorkerType` | دالة |
| `بدف_2_ماركدون_فاليداتورس_أساس_أساس_فاليداتور` | `pdf2markdown.validators.base.BaseValidator` | دالة |
| `بدف_2_ماركدون_فاليداتورس_أساس_أساس_فاليداتور_إنشاء_كوريكتيون_ينستروكتيونس` | `pdf2markdown.validators.base.BaseValidator.create_correction_instructions` | دالة |
| `بدف_2_ماركدون_فاليداتورس_أساس_أساس_فاليداتور_جلب_رول_بريفيكس` | `pdf2markdown.validators.base.BaseValidator.get_rule_prefix` | دالة |
| `بدف_2_ماركدون_فاليداتورس_أساس_أساس_فاليداتور_صفّي_يسويس_فور_فاليداتور` | `pdf2markdown.validators.base.BaseValidator.filter_issues_for_validator` | دالة |
| `بدف_2_ماركدون_فاليداتورس_أساس_أساس_فاليداتور_فاليدات` | `pdf2markdown.validators.base.BaseValidator.validate` | دالة |
| `بدف_2_ماركدون_فاليداتورس_أساس_أساس_فاليداتور_فاليدات_اند_كوريكت` | `pdf2markdown.validators.base.BaseValidator.validate_and_correct` | دالة |
| `بدف_2_ماركدون_فاليداتورس_أساس_فاليداتيون_نتيجة` | `pdf2markdown.validators.base.ValidationResult` | دالة |
| `بدف_2_ماركدون_فاليداتورس_أساس_فاليداتيون_نتيجة_جلب_يسويس_سوماري` | `pdf2markdown.validators.base.ValidationResult.get_issues_summary` | دالة |
| `بدف_2_ماركدون_فاليداتورس_أساس_فاليداتيون_يسوي` | `pdf2markdown.validators.base.ValidationIssue` | دالة |
| `بدف_2_ماركدون_فاليداتورس_أساس_فاليداتيون_يسوي_إلى_نص` | `pdf2markdown.validators.base.ValidationIssue.to_string` | دالة |
| `بدف_2_ماركدون_فاليداتورس_ريبيتيتيون_فاليداتور_ريبيتيتيون_فاليداتور` | `pdf2markdown.validators.repetition_validator.RepetitionValidator` | دالة |
| `بدف_2_ماركدون_فاليداتورس_ريبيتيتيون_فاليداتور_ريبيتيتيون_فاليداتور_إنشاء_كوريكتيون_ينستروكتيونس` | `pdf2markdown.validators.repetition_validator.RepetitionValidator.create_correction_instructions` | دالة |
| `بدف_2_ماركدون_فاليداتورس_ريبيتيتيون_فاليداتور_ريبيتيتيون_فاليداتور_جلب_رول_بريفيكس` | `pdf2markdown.validators.repetition_validator.RepetitionValidator.get_rule_prefix` | دالة |
| `بدف_2_ماركدون_فاليداتورس_ريبيتيتيون_فاليداتور_ريبيتيتيون_فاليداتور_فاليدات` | `pdf2markdown.validators.repetition_validator.RepetitionValidator.validate` | دالة |
| `بدف_2_ماركدون_فاليداتورس_فاكتوري_إنشاء_فاليداتور` | `pdf2markdown.validators.factory.create_validator` | دالة |
| `بدف_2_ماركدون_فاليداتورس_فاكتوري_إنشاء_فاليداتورس` | `pdf2markdown.validators.factory.create_validators` | دالة |
| `بدف_2_ماركدون_فاليداتورس_فاكتوري_ريجيستير_فاليداتور` | `pdf2markdown.validators.factory.register_validator` | دالة |
| `بدف_2_ماركدون_فاليداتورس_ماركدون_فاليداتور_ماركدون_فاليداتور` | `pdf2markdown.validators.markdown_validator.MarkdownValidator` | دالة |
| `بدف_2_ماركدون_فاليداتورس_ماركدون_فاليداتور_ماركدون_فاليداتور_إنشاء_كوريكتيون_ينستروكتيونس` | `pdf2markdown.validators.markdown_validator.MarkdownValidator.create_correction_instructions` | دالة |
| `بدف_2_ماركدون_فاليداتورس_ماركدون_فاليداتور_ماركدون_فاليداتور_جلب_رول_بريفيكس` | `pdf2markdown.validators.markdown_validator.MarkdownValidator.get_rule_prefix` | دالة |
| `بدف_2_ماركدون_فاليداتورس_ماركدون_فاليداتور_ماركدون_فاليداتور_فاليدات` | `pdf2markdown.validators.markdown_validator.MarkdownValidator.validate` | دالة |
| `بدف_2_ماركدون_كور_موديلس_باج` | `pdf2markdown.core.models.Page` | دالة |
| `بدف_2_ماركدون_كور_موديلس_باج_ميتاداتا` | `pdf2markdown.core.models.PageMetadata` | دالة |
| `بدف_2_ماركدون_كور_موديلس_باج_هل_بروسيسيد` | `pdf2markdown.core.models.Page.is_processed` | دالة |
| `بدف_2_ماركدون_كور_موديلس_بروسيسينج_ستاتوس` | `pdf2markdown.core.models.ProcessingStatus` | دالة |
| `بدف_2_ماركدون_كور_موديلس_دوكومينت` | `pdf2markdown.core.models.Document` | دالة |
| `بدف_2_ماركدون_كور_موديلس_دوكومينت_أضف_باج` | `pdf2markdown.core.models.Document.add_page` | دالة |
| `بدف_2_ماركدون_كور_موديلس_دوكومينت_جلب_باج` | `pdf2markdown.core.models.Document.get_page` | دالة |
| `بدف_2_ماركدون_كور_موديلس_دوكومينت_مارك_فيليد` | `pdf2markdown.core.models.Document.mark_failed` | دالة |
| `بدف_2_ماركدون_كور_موديلس_دوكومينت_مارك_كومبليت` | `pdf2markdown.core.models.Document.mark_complete` | دالة |
| `بدف_2_ماركدون_كور_يكسيبتيونس_LLM_كونيكتيون_خطأ` | `pdf2markdown.core.exceptions.LLMConnectionError` | دالة |
| `بدف_2_ماركدون_كور_يكسيبتيونس_PDF_إلى_ماركدون_خطأ` | `pdf2markdown.core.exceptions.PDFToMarkdownError` | دالة |
| `بدف_2_ماركدون_كور_يكسيبتيونس_باج_بارسينج_خطأ` | `pdf2markdown.core.exceptions.PageParsingError` | دالة |
| `بدف_2_ماركدون_كور_يكسيبتيونس_دوكومينت_بارسينج_خطأ` | `pdf2markdown.core.exceptions.DocumentParsingError` | دالة |
| `بدف_2_ماركدون_كور_يكسيبتيونس_كونفيجوراتيون_خطأ` | `pdf2markdown.core.exceptions.ConfigurationError` | دالة |
| `بدف_2_ماركدون_كور_يكسيبتيونس_كويوي_وفيرفلو_خطأ` | `pdf2markdown.core.exceptions.QueueOverflowError` | دالة |
| `بدف_2_ماركدون_كور_يكسيبتيونس_ملف_نوت_فاوند_خطأ` | `pdf2markdown.core.exceptions.FileNotFoundError` | دالة |
| `بدف_2_ماركدون_كور_يكسيبتيونس_ينفاليد_ملف_فورمات_خطأ` | `pdf2markdown.core.exceptions.InvalidFileFormatError` | دالة |
| `بدف_2_ماركدون_كور_ينتيرفاسيس_باج_بارسير` | `pdf2markdown.core.interfaces.PageParser` | دالة |
| `بدف_2_ماركدون_كور_ينتيرفاسيس_باج_بارسير_بارس` | `pdf2markdown.core.interfaces.PageParser.parse` | دالة |
| `بدف_2_ماركدون_كور_ينتيرفاسيس_باج_بارسير_كلينوب` | `pdf2markdown.core.interfaces.PageParser.cleanup` | دالة |
| `بدف_2_ماركدون_كور_ينتيرفاسيس_بيبيلين` | `pdf2markdown.core.interfaces.Pipeline` | دالة |
| `بدف_2_ماركدون_كور_ينتيرفاسيس_بيبيلين_بروسيس` | `pdf2markdown.core.interfaces.Pipeline.process` | دالة |
| `بدف_2_ماركدون_كور_ينتيرفاسيس_بيبيلين_جلب_ستاتوس` | `pdf2markdown.core.interfaces.Pipeline.get_status` | دالة |
| `بدف_2_ماركدون_كور_ينتيرفاسيس_بيبيلين_كانسيل` | `pdf2markdown.core.interfaces.Pipeline.cancel` | دالة |
| `بدف_2_ماركدون_كور_ينتيرفاسيس_دوكومينت_بارسير` | `pdf2markdown.core.interfaces.DocumentParser` | دالة |
| `بدف_2_ماركدون_كور_ينتيرفاسيس_دوكومينت_بارسير_بارس` | `pdf2markdown.core.interfaces.DocumentParser.parse` | دالة |
| `بدف_2_ماركدون_كور_ينتيرفاسيس_دوكومينت_بارسير_بارس_باج` | `pdf2markdown.core.interfaces.DocumentParser.parse_page` | دالة |
| `بدف_2_ماركدون_كور_ينتيرفاسيس_دوكومينت_بارسير_فاليدات_دوكومينت` | `pdf2markdown.core.interfaces.DocumentParser.validate_document` | دالة |
| `بدف_2_ماركدون_كور_ينتيرفاسيس_دوكومينت_بارسير_كلينوب` | `pdf2markdown.core.interfaces.DocumentParser.cleanup` | دالة |
| `بدف_2_ماركدون_لم_بروفيديرس_أساس_LLM_بروفيدير` | `pdf2markdown.llm_providers.base.LLMProvider` | دالة |
| `بدف_2_ماركدون_لم_بروفيديرس_أساس_LLM_بروفيدير_فاليدات_إعداد` | `pdf2markdown.llm_providers.base.LLMProvider.validate_config` | دالة |
| `بدف_2_ماركدون_لم_بروفيديرس_أساس_LLM_بروفيدير_كلينوب` | `pdf2markdown.llm_providers.base.LLMProvider.cleanup` | دالة |
| `بدف_2_ماركدون_لم_بروفيديرس_أساس_LLM_بروفيدير_ينفوك` | `pdf2markdown.llm_providers.base.LLMProvider.invoke` | دالة |
| `بدف_2_ماركدون_لم_بروفيديرس_أساس_LLM_بروفيدير_ينفوك_ويث_يماج` | `pdf2markdown.llm_providers.base.LLMProvider.invoke_with_image` | دالة |
| `بدف_2_ماركدون_لم_بروفيديرس_أساس_LLM_بروفيدير_ينفوك_ويث_يماج_أساس_64` | `pdf2markdown.llm_providers.base.LLMProvider.invoke_with_image_base64` | دالة |
| `بدف_2_ماركدون_لم_بروفيديرس_أساس_LLM_ريسبونس` | `pdf2markdown.llm_providers.base.LLMResponse` | دالة |
| `بدف_2_ماركدون_لم_بروفيديرس_ترانسفورميرس_ترانسفورميرس_LLM_بروفيدير` | `pdf2markdown.llm_providers.transformers.TransformersLLMProvider` | دالة |
| `بدف_2_ماركدون_لم_بروفيديرس_ترانسفورميرس_ترانسفورميرس_LLM_بروفيدير_فاليدات_إعداد` | `pdf2markdown.llm_providers.transformers.TransformersLLMProvider.validate_config` | دالة |
| `بدف_2_ماركدون_لم_بروفيديرس_ترانسفورميرس_ترانسفورميرس_LLM_بروفيدير_كلينوب` | `pdf2markdown.llm_providers.transformers.TransformersLLMProvider.cleanup` | دالة |
| `بدف_2_ماركدون_لم_بروفيديرس_ترانسفورميرس_ترانسفورميرس_LLM_بروفيدير_ينفوك` | `pdf2markdown.llm_providers.transformers.TransformersLLMProvider.invoke` | دالة |
| `بدف_2_ماركدون_لم_بروفيديرس_ترانسفورميرس_ترانسفورميرس_LLM_بروفيدير_ينفوك_ويث_يماج` | `pdf2markdown.llm_providers.transformers.TransformersLLMProvider.invoke_with_image` | دالة |
| `بدف_2_ماركدون_لم_بروفيديرس_ترانسفورميرس_ترانسفورميرس_LLM_بروفيدير_ينفوك_ويث_يماج_أساس_64` | `pdf2markdown.llm_providers.transformers.TransformersLLMProvider.invoke_with_image_base64` | دالة |
| `بدف_2_ماركدون_لم_بروفيديرس_فاكتوري_إنشاء_لم_بروفيدير` | `pdf2markdown.llm_providers.factory.create_llm_provider` | دالة |
| `بدف_2_ماركدون_لم_بروفيديرس_فاكتوري_إنشاء_لم_بروفيدير_فروم_ستشيما` | `pdf2markdown.llm_providers.factory.create_llm_provider_from_schema` | دالة |
| `بدف_2_ماركدون_لم_بروفيديرس_وبيني_افتح_AILLM_بروفيدير` | `pdf2markdown.llm_providers.openai.OpenAILLMProvider` | دالة |
| `بدف_2_ماركدون_لم_بروفيديرس_وبيني_افتح_AILLM_بروفيدير_فاليدات_إعداد` | `pdf2markdown.llm_providers.openai.OpenAILLMProvider.validate_config` | دالة |
| `بدف_2_ماركدون_لم_بروفيديرس_وبيني_افتح_AILLM_بروفيدير_كلينوب` | `pdf2markdown.llm_providers.openai.OpenAILLMProvider.cleanup` | دالة |
| `بدف_2_ماركدون_لم_بروفيديرس_وبيني_افتح_AILLM_بروفيدير_ينفوك` | `pdf2markdown.llm_providers.openai.OpenAILLMProvider.invoke` | دالة |
| `بدف_2_ماركدون_لم_بروفيديرس_وبيني_افتح_AILLM_بروفيدير_ينفوك_ويث_يماج` | `pdf2markdown.llm_providers.openai.OpenAILLMProvider.invoke_with_image` | دالة |
| `بدف_2_ماركدون_لم_بروفيديرس_وبيني_افتح_AILLM_بروفيدير_ينفوك_ويث_يماج_أساس_64` | `pdf2markdown.llm_providers.openai.OpenAILLMProvider.invoke_with_image_base64` | دالة |
| `بدف_2_ماركدون_وتيلس_إحصاءات_إحصاءات_تراكير` | `pdf2markdown.utils.statistics.StatisticsTracker` | دالة |
| `بدف_2_ماركدون_وتيلس_إحصاءات_إحصاءات_تراكير_بدء_باج_بارسينج` | `pdf2markdown.utils.statistics.StatisticsTracker.start_page_parsing` | دالة |
| `بدف_2_ماركدون_وتيلس_إحصاءات_إحصاءات_تراكير_بدء_باج_كونفيرسيون` | `pdf2markdown.utils.statistics.StatisticsTracker.start_page_conversion` | دالة |
| `بدف_2_ماركدون_وتيلس_إحصاءات_إحصاءات_تراكير_بدء_بارسينج` | `pdf2markdown.utils.statistics.StatisticsTracker.start_parsing` | دالة |
| `بدف_2_ماركدون_وتيلس_إحصاءات_إحصاءات_تراكير_بدء_بروسيس` | `pdf2markdown.utils.statistics.StatisticsTracker.start_process` | دالة |
| `بدف_2_ماركدون_وتيلس_إحصاءات_إحصاءات_تراكير_بدء_كونفيرسيون` | `pdf2markdown.utils.statistics.StatisticsTracker.start_conversion` | دالة |
| `بدف_2_ماركدون_وتيلس_إحصاءات_إحصاءات_تراكير_برينت_ريبورت` | `pdf2markdown.utils.statistics.StatisticsTracker.print_report` | دالة |
| `بدف_2_ماركدون_وتيلس_إحصاءات_إحصاءات_تراكير_جلب_سوماري_قاموس` | `pdf2markdown.utils.statistics.StatisticsTracker.get_summary_dict` | دالة |
| `بدف_2_ماركدون_وتيلس_إحصاءات_إحصاءات_تراكير_جينيرات_ريبورت` | `pdf2markdown.utils.statistics.StatisticsTracker.generate_report` | دالة |
| `بدف_2_ماركدون_وتيلس_إحصاءات_إحصاءات_تراكير_ريكورد_باج_فيلور` | `pdf2markdown.utils.statistics.StatisticsTracker.record_page_failure` | دالة |
| `بدف_2_ماركدون_وتيلس_إحصاءات_إحصاءات_تراكير_ريكورد_فاليداتيون_إحصاءات` | `pdf2markdown.utils.statistics.StatisticsTracker.record_validation_stats` | دالة |
| `بدف_2_ماركدون_وتيلس_إحصاءات_إحصاءات_تراكير_فورمات_دوراتيون` | `pdf2markdown.utils.statistics.StatisticsTracker.format_duration` | دالة |
| `بدف_2_ماركدون_وتيلس_إحصاءات_إحصاءات_تراكير_نهاية_باج_بارسينج` | `pdf2markdown.utils.statistics.StatisticsTracker.end_page_parsing` | دالة |
| `بدف_2_ماركدون_وتيلس_إحصاءات_إحصاءات_تراكير_نهاية_باج_كونفيرسيون` | `pdf2markdown.utils.statistics.StatisticsTracker.end_page_conversion` | دالة |
| `بدف_2_ماركدون_وتيلس_إحصاءات_إحصاءات_تراكير_نهاية_بارسينج` | `pdf2markdown.utils.statistics.StatisticsTracker.end_parsing` | دالة |
| `بدف_2_ماركدون_وتيلس_إحصاءات_إحصاءات_تراكير_نهاية_بروسيس` | `pdf2markdown.utils.statistics.StatisticsTracker.end_process` | دالة |
| `بدف_2_ماركدون_وتيلس_إحصاءات_إحصاءات_تراكير_نهاية_كونفيرسيون` | `pdf2markdown.utils.statistics.StatisticsTracker.end_conversion` | دالة |
| `بدف_2_ماركدون_وتيلس_إحصاءات_باج_إحصاءات` | `pdf2markdown.utils.statistics.PageStatistics` | دالة |
| `بدف_2_ماركدون_وتيلس_إحصاءات_جلب_إحصاءات` | `pdf2markdown.utils.statistics.get_statistics` | دالة |
| `بدف_2_ماركدون_وتيلس_إحصاءات_جلب_إحصاءات_تراكير` | `pdf2markdown.utils.statistics.get_statistics_tracker` | دالة |
| `بدف_2_ماركدون_وتيلس_إحصاءات_ريسيت_إحصاءات` | `pdf2markdown.utils.statistics.reset_statistics` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_إعداد_هاشير` | `pdf2markdown.utils.cache_manager.ConfigHasher` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_إعداد_هاشير_هاش_باج_إعداد` | `pdf2markdown.utils.cache_manager.ConfigHasher.hash_page_config` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_إعداد_هاشير_هاش_دوكومينت_إعداد` | `pdf2markdown.utils.cache_manager.ConfigHasher.hash_document_config` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_دوكومينت_هاشير` | `pdf2markdown.utils.cache_manager.DocumentHasher` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_دوكومينت_هاشير_هاش_دوكومينت` | `pdf2markdown.utils.cache_manager.DocumentHasher.hash_document` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_ذاكرة_مؤقتة_ماناجير` | `pdf2markdown.utils.cache_manager.CacheManager` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_ذاكرة_مؤقتة_ماناجير_امسح_ذاكرة_مؤقتة` | `pdf2markdown.utils.cache_manager.CacheManager.clear_cache` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_ذاكرة_مؤقتة_ماناجير_جلب_دوكومينت_ذاكرة_مؤقتة_دير` | `pdf2markdown.utils.cache_manager.CacheManager.get_document_cache_dir` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_ذاكرة_مؤقتة_ماناجير_جلب_ذاكرة_مؤقتة_إحصاءات` | `pdf2markdown.utils.cache_manager.CacheManager.get_cache_stats` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_ذاكرة_مؤقتة_ماناجير_جلب_ماركدون_ذاكرة_مؤقتة` | `pdf2markdown.utils.cache_manager.CacheManager.get_markdown_cache` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_ذاكرة_مؤقتة_ماناجير_جلب_يماج_ذاكرة_مؤقتة` | `pdf2markdown.utils.cache_manager.CacheManager.get_image_cache` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_ذاكرة_مؤقتة_ماناجير_حمّل_دوكومينت_ميتاداتا` | `pdf2markdown.utils.cache_manager.CacheManager.load_document_metadata` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_ذاكرة_مؤقتة_ماناجير_ساف_دوكومينت_ميتاداتا` | `pdf2markdown.utils.cache_manager.CacheManager.save_document_metadata` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_ذاكرة_مؤقتة_ماناجير_كلينوب_ولد_كاتشيس` | `pdf2markdown.utils.cache_manager.CacheManager.cleanup_old_caches` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_ماركدون_ذاكرة_مؤقتة` | `pdf2markdown.utils.cache_manager.MarkdownCache` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_ماركدون_ذاكرة_مؤقتة_جلب_ماركدون_مسار` | `pdf2markdown.utils.cache_manager.MarkdownCache.get_markdown_path` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_ماركدون_ذاكرة_مؤقتة_جلب_مخزّن_باجيس` | `pdf2markdown.utils.cache_manager.MarkdownCache.get_cached_pages` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_ماركدون_ذاكرة_مؤقتة_جلب_مخزّن_ماركدون` | `pdf2markdown.utils.cache_manager.MarkdownCache.get_cached_markdown` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_ماركدون_ذاكرة_مؤقتة_ساف_إعداد` | `pdf2markdown.utils.cache_manager.MarkdownCache.save_config` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_ماركدون_ذاكرة_مؤقتة_ساف_ماركدون` | `pdf2markdown.utils.cache_manager.MarkdownCache.save_markdown` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_ماركدون_ذاكرة_مؤقتة_هل_فاليد` | `pdf2markdown.utils.cache_manager.MarkdownCache.is_valid` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_ماركدون_ذاكرة_مؤقتة_ينفاليدات` | `pdf2markdown.utils.cache_manager.MarkdownCache.invalidate` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_يماج_ذاكرة_مؤقتة` | `pdf2markdown.utils.cache_manager.ImageCache` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_يماج_ذاكرة_مؤقتة_جلب_مخزّن_يماجيس` | `pdf2markdown.utils.cache_manager.ImageCache.get_cached_images` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_يماج_ذاكرة_مؤقتة_جلب_يماج_مسار` | `pdf2markdown.utils.cache_manager.ImageCache.get_image_path` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_يماج_ذاكرة_مؤقتة_ساف_إعداد` | `pdf2markdown.utils.cache_manager.ImageCache.save_config` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_يماج_ذاكرة_مؤقتة_هل_فاليد` | `pdf2markdown.utils.cache_manager.ImageCache.is_valid` | دالة |
| `بدف_2_ماركدون_وتيلس_ذاكرة_مؤقتة_ماناجير_يماج_ذاكرة_مؤقتة_ينفاليدات` | `pdf2markdown.utils.cache_manager.ImageCache.invalidate` | دالة |
| `بدف_2_ماركدون_وتيلس_لوجير_سيتوب_تسجيل` | `pdf2markdown.utils.logger.setup_logging` | دالة |
| `بدف_2_ماركدون_وتيلس_ماركدون_كلينير_احذف_ماركدون_فينسيس` | `pdf2markdown.utils.markdown_cleaner.remove_markdown_fences` | دالة |
| `بدف_2_ماركدون_وتيلس_ماركدون_كلينير_كلين_لم_اوتبوت` | `pdf2markdown.utils.markdown_cleaner.clean_llm_output` | دالة |
