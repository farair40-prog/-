https://github.com/farair40-prog/-.git# -
موقع إلكتروني https://gemini.google.com/share/2d75f5a81573
                import React, { useState, useEffect } from 'react';
import { Quote, Copy, Shuffle, Check, Twitter, BookOpen } from 'lucide-react';

// قاعدة بيانات مصغرة للاقتباسات
const quotesData = [
  {
    id: 1,
    text: "النجاح ليس النهاية، والفشل ليس قاتلاً: إنها الشجاعة لمواصلة الطريق هي ما يهم.",
    author: "ونستون تشرشل",
    category: "نجاح"
  },
  {
    id: 2,
    text: "لا تحزن إذا جاءك سهم قاتل من أقرب الناس إلى قلبك، فسوف تجد من ينزع السهم ويعيد لك الحياة والابتسامة.",
    author: "نجيب محفوظ",
    category: "أدب"
  },
  {
    id: 3,
    text: "العقل زينة، والجهل آفة.",
    author: "مثل عربي",
    category: "حكمة"
  },
  {
    id: 4,
    text: "الحب لا يعتمد على الوقت بل يعتمد على الإحساس.",
    author: "نزار قباني",
    category: "حب"
  },
  {
    id: 5,
    text: "السر في النجاح هو أن تتعلم كيف تستخدم الألم والمتعة بدلاً من السماح للألم والمتعة باستخدامك.",
    author: "توني روبنز",
    category: "نجاح"
  },
  {
    id: 6,
    text: "كل ما تود أن تكونه، أنت قادر عليه.",
    author: "جلال الدين الرومي",
    category: "تحفيز"
  },
  {
    id: 7,
    text: "القراءة تصنع إنساناً كاملاً، والمشورة تصنع إنساناً مستعداً، والكتابة تصنع إنساناً دقيقاً.",
    author: "فرانسيس بيكون",
    category: "أدب"
  },
  {
    id: 8,
    text: "من لم يذق مر التعلم ساعة، تجرع ذل الجهل طول حياته.",
    author: "الإمام الشافعي",
    category: "حكمة"
  },
  {
    id: 9,
    text: "الطريقة الوحيدة للقيام بعمل عظيم هي أن تحب ما تفعله.",
    author: "ستيف جوبز",
    category: "نجاح"
  },
  {
    id: 10,
    text: "سلامٌ على من ندعو لهم بالخير غيباً وهم لا يعلمون.",
    author: "محمود درويش",
    category: "حب"
  }
];

// استخراج التصنيفات الفريدة
const categories = ["الكل", ...new Set(quotesData.map(q => q.category))];

export default function App() {
  const [activeCategory, setActiveCategory] = useState("الكل");
  const [randomQuote, setRandomQuote] = useState(null);
  const [copiedId, setCopiedId] = useState(null);

  // اختيار اقتباس عشوائي عند تحميل الصفحة
  useEffect(() => {
    generateRandomQuote();
  }, []);

  const generateRandomQuote = () => {
    const randomIndex = Math.floor(Math.random() * quotesData.length);
    setRandomQuote(quotesData[randomIndex]);
  };

  const handleCopy = (text, id) => {
    // استخدام طريقة بديلة للنسخ تتوافق مع بيئة المتصفح
    const textArea = document.createElement("textarea");
    textArea.value = text;
    document.body.appendChild(textArea);
    textArea.select();
    try {
      document.execCommand('copy');
      setCopiedId(id);
      setTimeout(() => setCopiedId(null), 2000);
    } catch (err) {
      console.error('فشل في نسخ النص', err);
    }
    document.body.removeChild(textArea);
  };

  // تصفية الاقتباسات بناءً على التصنيف المحدد
  const filteredQuotes = activeCategory === "الكل" 
    ? quotesData 
    : quotesData.filter(q => q.category === activeCategory);

  return (
    <div dir="rtl" className="min-h-screen bg-gray-50 text-gray-800 font-sans selection:bg-indigo-200 selection:text-indigo-900">
      
      {/* Header */}
      <header className="bg-white shadow-sm sticky top-0 z-10">
        <div className="max-w-6xl mx-auto px-4 py-4 flex justify-between items-center">
          <div className="flex items-center gap-2 text-indigo-600">
            <BookOpen size={28} className="text-indigo-600" />
            <h1 className="text-2xl font-bold tracking-tight">روائع <span className="text-gray-800">الاقتباسات</span></h1>
          </div>
          <a href="#" className="text-sm font-medium text-gray-500 hover:text-indigo-600 transition-colors">عن الموقع</a>
        </div>
      </header>

      <main className="max-w-6xl mx-auto px-4 py-8">
        
        {/* Featured Random Quote Section */}
        {randomQuote && (
          <section className="mb-12 bg-gradient-to-br from-indigo-600 to-purple-700 rounded-2xl p-8 md:p-12 text-white shadow-lg relative overflow-hidden">
            <Quote size={120} className="absolute -top-6 -right-6 text-white opacity-10 rotate-180" />
            <div className="relative z-10">
              <span className="inline-block px-3 py-1 bg-white/20 rounded-full text-xs font-semibold tracking-wider mb-6 backdrop-blur-sm">
                اقتباس اليوم
              </span>
              <p className="text-2xl md:text-4xl font-medium leading-relaxed mb-6">
                "{randomQuote.text}"
              </p>
              <div className="flex flex-col md:flex-row md:items-center justify-between gap-6">
                <p className="text-lg md:text-xl text-indigo-100 font-light">
                  — {randomQuote.author}
                </p>
                <div className="flex gap-3">
                  <button 
                    onClick={() => handleCopy(`${randomQuote.text} - ${randomQuote.author}`, 'random')}
                    className="flex items-center gap-2 bg-white/10 hover:bg-white/20 transition-colors px-4 py-2 rounded-lg text-sm font-medium backdrop-blur-sm"
                  >
                    {copiedId === 'random' ? <Check size={18} /> : <Copy size={18} />}
                    {copiedId === 'random' ? 'تم النسخ' : 'نسخ'}
                  </button>
                  <button 
                    onClick={generateRandomQuote}
                    className="flex items-center gap-2 bg-white text-indigo-600 hover:bg-gray-100 transition-colors px-4 py-2 rounded-lg text-sm font-bold shadow-sm"
                  >
                    <Shuffle size={18} />
                    اقتباس آخر
                  </button>
                </div>
              </div>
            </div>
          </section>
        )}

        {/* Categories Filter */}
        <section className="mb-8">
          <div className="flex flex-wrap gap-3 justify-center md:justify-start">
            {categories.map((category) => (
              <button
                key={category}
                onClick={() => setActiveCategory(category)}
                className={`px-5 py-2.5 rounded-full text-sm font-medium transition-all duration-300 ${
                  activeCategory === category
                    ? 'bg-indigo-600 text-white shadow-md transform scale-105'
                    : 'bg-white text-gray-600 hover:bg-indigo-50 hover:text-indigo-600 border border-gray-200'
                }`}
              >
                {category}
              </button>
            ))}
          </div>
        </section>

        {/* Quotes Grid */}
        <section className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
          {filteredQuotes.map((quote) => (
            <div 
              key={quote.id} 
              className="bg-white rounded-xl p-6 shadow-sm border border-gray-100 hover:shadow-md transition-shadow duration-300 flex flex-col justify-between group"
            >
              <div>
                <Quote size={24} className="text-indigo-200 mb-4 rotate-180" />
                <p className="text-gray-700 text-lg leading-relaxed mb-6">
                  {quote.text}
                </p>
              </div>
              
              <div className="flex items-center justify-between mt-4 pt-4 border-t border-gray-50">
                <div>
                  <h3 className="font-semibold text-gray-900">{quote.author}</h3>
                  <span className="text-xs text-indigo-500 font-medium bg-indigo-50 px-2 py-1 rounded-md mt-1 inline-block">
                    {quote.category}
                  </span>
                </div>
                
                <div className="flex gap-2 opacity-0 group-hover:opacity-100 transition-opacity">
                  <button 
                    onClick={() => handleCopy(`${quote.text} - ${quote.author}`, quote.id)}
                    className="p-2 text-gray-400 hover:text-indigo-600 hover:bg-indigo-50 rounded-lg transition-colors"
                    title="نسخ الاقتباس"
                  >
                    {copiedId === quote.id ? <Check size={18} className="text-green-500" /> : <Copy size={18} />}
                  </button>
                </div>
              </div>
            </div>
          ))}
        </section>

        {/* Empty State */}
        {filteredQuotes.length === 0 && (
          <div className="text-center py-20">
            <p className="text-gray-500 text-lg">لا توجد اقتباسات في هذا التصنيف حالياً.</p>
          </div>
        )}

      </main>

      {/* Footer */}
      <footer className="bg-white border-t border-gray-200 mt-12 py-8">
        <div className="max-w-6xl mx-auto px-4 text-center text-gray-500 flex flex-col items-center gap-4">
          <BookOpen size={24} className="text-gray-300" />
          <p>© {new Date().getFullYear()} روائع الاقتباسات. جميع الحقوق محفوظة.</p>
        </div>
      </footer>

    </div>
  );
}
