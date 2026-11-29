# Praktiki İş 1: Şəxsi Təhsil Planı Agenti (`EduPlan-AutoGPT`)

## 1. Agentin Konfiqurasiyası
- **Agent Name:** `EduPlan-AutoGPT`
- **Role:** İstifadəçinin mövcud bilik səviyyəsinə və gündəlik vaxt limitinə uyğun 30 günlük təhsil cədvəli quran avtonom agent.
- **Goal:** Python və Süni İntellekt əsasları üzrə gündə 2 saatlıq dərs və praktika ilə 30 günlük şəxsi təhsil planı hazırla (hər 7-ci gün təkrar/test olmaqla).

---

## 2. AutoGPT İcra Dövrü (Execution Logs)

[CYCLE 1]
THOUGHT: 30 günlük effektiv təhsil planı qurmaq üçün mövzunu 4 həftəlik məntiqi bloka bölməliyəm.
REASONING: Nəzəriyyə və praktika paralel getmədikdə öyrənmə qalıcı olmur.
ACTION: decompose_curriculum(duration="30_days", daily_hours=2)
RESULT: 4 həftəlik modul strukturu yaradıldı.

[CYCLE 2]
THOUGHT: İndi 4 həftəlik planı 30 günlük cədvələ çevirməli və hər 7-ci günə yoxlama testi əlavə etməliyəm.
REASONING: Mütəmadi özünüqiymətləndirmə bilik boşluqlarını vaxtında aşkar edir.
ACTION: generate_schedule_table(format="30_days_structured")
RESULT: 30 günlük cədvəl tamamlandı. TASK_COMPLETE.

---

## 3. Agentin Hazırladığı 30 Günlük Cədvəl

| Günlər | Həftəlik Mərhələ | Gündəlik Tapşırıq (2 saat) | Praktiki Nəticə / Yoxlama |
| :--- | :--- | :--- | :--- |
| **1–6-cı günlər** | **Həftə 1:** Əsaslar və Sintaksis | Dəyişənlər, dövrlər, funksiyalar, siyahılar və lüğətlər | 15 alqoritmik məsələ həlli |
| **7-ci gün** | **Həftə 1 Yekun** | Keçilənlərin təkrarı və səhvlərin analizi | Mini-test (20 sual) |
| **8–13-cü günlər** | **Həftə 2:** Məlumatlarla İş | Fayllarla iş, NumPy və Pandas əsasları | Kiçik CSV cədvəlinin təhlili |
| **14-cü gün** | **Həftə 2 Yekun** | Məlumat təmizləmə və qrafik çıxarma | Praktiki tapşırıq təhvili |
| **15–20-cü günlər** | **Həftə 3:** Süni İntellekt Giriş | Klassifikasiya, reqressiya və sadə modellər | İlk ML modelinin qurulması |
| **21-ci gün** | **Həftə 3 Yekun** | Model dəqiqliyinin ölçülməsi | Nəticələrin müqayisəsi |
| **22–28-ci günlər** | **Həftə 4:** Yekun Layihə | Seçilmiş mövzu üzrə kiçik tətbiqin hazırlanması | İşlək layihə prototipi |
| **29–30-cu günlər** | **Final Qiymətləndirmə** | Layihənin sənədləşdirilməsi və ümumi təkrar | Tamamlanmış 30 günlük hesabat |
