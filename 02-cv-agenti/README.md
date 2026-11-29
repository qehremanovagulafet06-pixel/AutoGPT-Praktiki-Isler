# Praktiki İş 2: CV Agenti (`ResumeBuilder-AutoGPT`)

## 1. Agentin Konfiqurasiyası
- **Agent Name:** `ResumeBuilder-AutoGPT`
- **Role:** Namizədin bacarıqları, layihələri və hədəf vəzifəsinə uyğun strukturlaşdırılmış CV hazırlayan avtonom agent.
- **Goal:** Kiçik səviyyəli proqramçı / texniki mütəxəssis namizədi üçün aydın, oxunaqlı və nəticəyönümlü CV nümunəsi yarat.

---

## 2. AutoGPT İcra Dövrü (Execution Logs)

[CYCLE 1]
THOUGHT: Güclü CV qurmaq üçün əvvəlcə namizədin əsas bölmələrini (xülasə, bacarıqlar, layihələr, təhsil) müəyyənləşdirməliyəm.
REASONING: Vakansiya tələblərinə uyğun strukturlaşdırılmış CV oxunuqluluğu artırır.
ACTION: analyze_target_role(role="Junior Software / AI Developer")
RESULT: 4 əsas CV bölməsi seçildi və məzmun planı hazırlandı.

[CYCLE 2]
THOUGHT: İndi seçilmiş bölmələri qısa, konkret və ölçülə bilən ifadələrlə doldurmalıyam.
REASONING: Ümumi ifadələr əvəzinə konkret bacarıq və nəticələr namizədi daha aydın göstərir.
ACTION: generate_cv_draft(format="structured_cv")
RESULT: Hazır CV nümunəsi yaradıldı. TASK_COMPLETE.

---

## 3. Agentin Hazırladığı CV Nümunəsi

| Bölmə | Məzmun |
| :--- | :--- |
| **Ad / Soyad və Hədəf Rol** | **Gülafət Qəhrəmanova** — Proqramlaşdırma və Süni İntellekt üzrə Kiçik Mütəxəssis |
| **Əlaqə** | Bakı, Azərbaycan \| `gulafet.example@mail.com` \| `github.com/qehremanovagulafet06-pixel` |
| **Qısa Xülasə** | Riyaziyyat, alqoritmlər, proqramlaşdırma əsasları və süni intellekt modelləşdirməsi üzrə nəzəri və praktiki biliklərə malik tələbə. Məsələləri mərhələli analiz etmək və nəticələri sənədləşdirmək bacarığı var. |
| **Texniki Bacarıqlar** | Python, SQL, alqoritmik məntiq, verilənlər bazası əsasları, süni intellekt və neyron şəbəkə əsasları, Git/GitHub |
| **Praktiki Layihələr** | AutoGPT praktiki ssenariləri (şəxsi təhsil planı, CV, büdcə və onlayn mağaza analizi), alqoritm və laboratoriya işləri |
| **Təhsil və Dillər** | Ali təhsil (davam edən) — Texniki ixtisas \| Dillər: Azərbaycan dili (ana dili), İngilis dili (texniki oxu) |
