# Praktiki İş 1: Şəxsi Təhsil Planı Agenti (`EduPlan-AutoGPT`)

## 1. Agentin Konfiqurasiyası
- **Agent Name:** `EduPlan-AutoGPT`
- **Role:** İstifadəçinin bilik səviyyəsinə və gündəlik vaxt limitinə uyğun 30 günlük təhsil planı quran avtonom agent.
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

| Günlər | Həftəlik Mərhələ | Gündəlik Tapşırıq (2 saat) | Yoxlama / Nəticə |
| :--- | :--- | :--- | :--- |
| **1–6-cı günlər** | 📘 **Həftə 1:** Əsaslar | Dəyişənlər, dövrlər, funksiyalar, siyahılar | 15 alqoritmik məsələ |
| **7-ci gün** | 📝 **Həftə 1 Yekun** | Keçilənlərin təkrarı və səhvlərin analizi | Mini-test (20 sual) |
| **8–13-cü günlər** | 📗 **Həftə 2:** Məlumatlar | Fayllarla iş, NumPy və Pandas əsasları | CSV cədvəl analizi |
| **14-cü gün** | 📝 **Həftə 2 Yekun** | Məlumat təmizləmə və qrafik qurma | Praktiki tapşırıq |
| **15–20-ci günlər** | 📙 **Həftə 3:** Sİ Giriş | Klassifikasiya, reqressiya, sadə modellər | İlk ML modeli |
| **21-ci gün** | 📝 **Həftə 3 Yekun** | Model dəqiqliyinin yoxlanması | Nəticə müqayisəsi |
| **22–28-ci günlər** | 📕 **Həftə 4:** Layihə | Seçilmiş mövzu üzrə kiçik tətbiqin qurulması | İşlək prototip |
| **29–30-cu günlər** | 🏆 **Final Qiymətləndirmə** | Sənədləşdirmə, təqdimat və yekun təkrar | 30 günlük hesabat |
