# Praktiki İş 1: Şəxsi Təhsil Planı Agenti (`EduPlan-AutoGPT`)

## 1. Agentin Konfiqurasiyası
- **Agent Name:** `EduPlan-AutoGPT`
- **Role:** İstifadəçinin mövcud bilik səviyyəsinə və gündəlik vaxt limitinə uyğun 30 günlük təhsil cədvəli quran avtonom agent.
- **Goal:** Python və Süni İntellekt əsasları üzrə gündə 2 saatlıq dərs və praktika ilə 30 günlük şəxsi təhsil planı hazırla (hər 7-ci gün təkrar/test olmaqla).

---

## 2. AutoGPT İcra Dövrü (Execution Logs)

```text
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
