# مختبر تنبؤ الفروع | Branch Predictor Lab

**المبرمج مرتضى / Programmer Mortada**

## العربية
مختبر هندسة كمبيوتر حقيقي: ثمانية متنبئات فروع بقواعدها المنشورة — ثابت غير مأخوذ، ثابت BTFNT، ‏1-bit، ‏Bimodal بعدّادات 2-bit مشبعة، ‏Gshare (PC XOR سجل التاريخ العام)، محلي مستويان، ‏Tournament (Bimodal مقابل Gshare) بمختار 2-bit يتحرك عند الاختلاف فقط، وPerceptron جيمينيز-لين بعتبة θ=⌊1.93h+14⌋ وأوزان مشبعة — تعمل كلها على أثر الفروع نفسه وتُقارن بالدقة والإخفاقات وMPKI ودورات عقوبة خط الأنابيب وحجم تخزين الحالة بالبت.

- أنماط مولّدة ببذرة ثابتة معلنة كأنماط تعليمية (حلقات متداخلة، فروع مترابطة، متناوبة/دورية، منحازة، مفسّر بايت كود، عشوائي صعب)، أو الصق/ارفع أثراً حقيقياً من أدواتك: سطر لكل فرع `0x401000 T` أو `4202496,1` وكلمة `backward` اختيارية. الفهرسة بـ(PC>>2)، والحد الأقصى 200000 فرع. نمطا الحلقات والمتناوبة حتميان لا يعتمدان على البذرة، وعند تجاوز بتات التاريخ العام بتات الفهرسة يُطوى GHR بـXOR (folded history)، وPerceptron يستخدم مداخل/4 وحدات.
- لوحة تحكم بارزة بـ10 مؤشرات حقيقية، رسم دقة، منحنى إخفاقات تراكمية، جدول مقارنة، أكثر الفروع إخفاقاً، ومفتش خطوة بخطوة يعرض تنبؤ كل متنبئ وحالة GHR عند أي فرع.
- إعدادات حية: حجم الجدول، أطوال التاريخ العام/المحلي/Perceptron، عقوبة الإخفاق، وكثافة الفروع لحساب MPKI. تصدير الأثر والنتائج CSV/JSON.
- ثنائي اللغة عربي RTL / إنجليزي LTR، ومساعد صابونة AI 🔴 بعينين تتبعان المؤشر يجيب محلياً عن المشروع ونتائج أثرك، والأسئلة العامة عبر خدمة صابونة دون أي مفتاح منك.

**المعاينة:** https://murtaza-omr.github.io/branch-predictor-lab/

### طريقة الاستخدام
1. ولّد نمطاً أو الصق أثرك الحقيقي.
2. غيّر حجم الجدول وأطوال التاريخ وراقب اللوحة والجدول والرسوم.
3. افحص أي فرع بالمؤشر خطوة بخطوة.
4. قارن MPKI والدورات والتخزين وصدّر النتائج.

**صدق علمي:** الأنماط المولّدة تعليمية وليست آثار برامج حقيقية؛ أثرك الملصوق يُحسب كما هو. لا BTB ولا توقع هدف ولا خط أنابيب كامل هنا — عقوبة الإخفاق رقم تختاره أنت.

## English
A real computer-engineering lab: eight branch predictors with their published rules — static not-taken, static BTFNT, 1-bit, bimodal 2-bit saturating counters, gshare (PC XOR global history), local two-level, tournament (bimodal vs gshare) with a 2-bit chooser that moves only on disagreement, and the Jimenez–Lin perceptron with θ=⌊1.93h+14⌋ and saturating weights — all run on the same branch trace and compared by accuracy, misses, MPKI, pipeline penalty cycles and state storage bits.

- Seeded generated patterns declared as teaching patterns (nested loops, correlated, alternating/periodic, biased, bytecode-interpreter dispatch, hard random), or paste/upload a real trace from your tools: one branch per line, `0x401000 T` or `4202496,1`, optional word `backward`. Indexing uses (PC>>2), capped at 200,000 branches. The nested-loop and alternating patterns are deterministic and ignore the seed; when global-history bits exceed index bits the GHR is XOR-folded (folded history), and the perceptron uses entries/4 units.
- Prominent 10-indicator dashboard, accuracy chart, cumulative-miss curve, comparison table, most-mispredicted branches, and a step inspector showing every predictor's call and the GHR at any branch.
- Live configuration: table size, global/local/perceptron history lengths, mispredict penalty, and branch density for MPKI. Export trace and results as CSV/JSON.
- Fully bilingual Arabic RTL / English LTR, with the Sabouna AI 🔴 assistant (eyes follow your pointer) answering project and trace-result questions locally and general questions via the Sabouna service — no key from you, ever.

**Live preview:** https://murtaza-omr.github.io/branch-predictor-lab/

### How to use
1. Generate a pattern or paste your real trace.
2. Change table size and history lengths; watch the dashboard, table and charts.
3. Inspect any branch with the step slider.
4. Compare MPKI, cycles and storage, then export.

**Scientific honesty:** generated patterns are teaching patterns, not real program traces; your pasted trace is computed as-is. No BTB, target prediction or full pipeline here — the mispredict penalty is a number you choose.

## Contact | التواصل
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

المبرمج مرتضى / Programmer Mortada
