import React, { useState, useEffect } from 'react';
import { 
  BookOpen, 
  CheckCircle, 
  Library, 
  Layers, 
  Languages, 
  Moon, 
  Sun,
  ShieldCheck,
  AlertTriangle,
  Search,
  BookMarked
} from 'lucide-react';

// --- Data ---

const sixBooksData = [
  { id: 1, scholar: "Muhammad ibn Isma'il al-Bukhari", dates: "810-870", collection: "Sahih al-Bukhari (صحيح البخاري)", origin: "Bukhara, present-day Uzbekistan", count: "Approx. 7,300" },
  { id: 2, scholar: "Muslim ibn al-Hajjaj al-Naysaburi", dates: "819-875", collection: "Sahih Muslim (صحيح مسلم)", origin: "Nishapur, present-day Iran", count: "Approx. 7,400" },
  { id: 3, scholar: "Abu Dawud Sulayman al-Sijistani", dates: "817-889", collection: "Sunan Abi Dawud (سنن أبي داود)", origin: "Sijistan, present-day Afghanistan", count: "Approx. 4,800" },
  { id: 4, scholar: "Abu 'Isa Muhammad al-Tirmidhi", dates: "824-892", collection: "Sunan al-Tirmidhi (سنن الترمذي)", origin: "Tirmidh, present-day Uzbekistan", count: "Approx. 4,000" },
  { id: 5, scholar: "Abu Abd al-Rahman Ahmad al-Nasa'i", dates: "829-915", collection: "Sunan al-Nasa'i (سنن النسائي)", origin: "Nasa, present-day Turkmenistan", count: "Approx. 5,700" },
  { id: 6, scholar: "Abu Abdullah Muhammad al-Qazwini", dates: "824-887", collection: "Sunan Ibn Majah (سنن ابن ماجه)", origin: "Qazvin, present-day Iran", count: "Approx. 4,000" }
];

const glossaryTerms = [
  { term: "Hadith", definition: "A report about the Prophet's sayings, actions, approvals or descriptions." },
  { term: "'Ulum al-Hadith", definition: "The science of studying and verifying Hadith." },
  { term: "Sanad", definition: "The chain of narrators transmitting the report." },
  { term: "Matn", definition: "The actual text or content of the Hadith." },
  { term: "Muhaddith", definition: "A Hadith scholar." },
  { term: "'Adalah", definition: "Narrator integrity and uprightness." },
  { term: "Dabt", definition: "Narrator precision and accuracy." },
  { term: "Ittisal al-Sanad", definition: "Continuity of the chain (each narrator directly received it from the preceding one)." },
  { term: "Shudhudh", definition: "An irregularity in a narration where it contradicts a stronger report." },
  { term: "'Illah", definition: "A hidden defect affecting the authenticity of a report." },
  { term: "Sahih", definition: "Authentic Hadith meeting all five essential criteria." },
  { term: "Hasan", definition: "Acceptable Hadith with comparatively lower narrator precision than Sahih." },
  { term: "Da'if", definition: "Weak Hadith that does not meet one or more required criteria for acceptance." },
  { term: "Mawdu'", definition: "Fabricated report falsely attributed to the Prophet." },
  { term: "'Ilm al-Rijal", definition: "The study of narrators and their biographies to determine reliability." }
];

// --- Components ---

const Flashcard = ({ term, definition }) => {
  const [isFlipped, setIsFlipped] = useState(false);

  return (
    <div 
      className="relative w-full h-48 sm:h-40 cursor-pointer group perspective-1000"
      onClick={() => setIsFlipped(!isFlipped)}
    >
      <div className={`w-full h-full duration-500 transform-style-3d relative transition-transform ${isFlipped ? 'rotate-y-180' : ''}`}>
        {/* Front of card */}
        <div className="absolute w-full h-full backface-hidden bg-white dark:bg-slate-800 border-2 border-indigo-100 dark:border-slate-700 rounded-xl shadow-sm flex items-center justify-center p-6 text-center hover:border-indigo-300 dark:hover:border-indigo-500 transition-colors">
          <h3 className="text-xl font-bold text-slate-800 dark:text-indigo-300">{term}</h3>
          <p className="absolute bottom-3 text-xs text-slate-400 dark:text-slate-500 uppercase tracking-widest font-semibold">Tap to flip</p>
        </div>
        
        {/* Back of card */}
        <div className="absolute w-full h-full backface-hidden rotate-y-180 bg-indigo-50 dark:bg-indigo-900/30 border-2 border-indigo-200 dark:border-indigo-500/50 rounded-xl shadow-sm flex items-center justify-center p-6 text-center">
          <p className="text-slate-700 dark:text-slate-200 text-sm sm:text-base font-medium">{definition}</p>
        </div>
      </div>
    </div>
  );
};

export default function App() {
  const [activeTab, setActiveTab] = useState('basics');
  const [darkMode, setDarkMode] = useState(false);

  // Initialize theme based on system preference (optional, defaulting to light here)
  useEffect(() => {
    if (window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches) {
      setDarkMode(true);
    }
  }, []);

  const tabs = [
    { id: 'basics', label: 'Basics', icon: <BookOpen className="w-5 h-5 mr-2" /> },
    { id: 'verification', label: 'Verification', icon: <ShieldCheck className="w-5 h-5 mr-2" /> },
    { id: 'books', label: 'The Six Books', icon: <Library className="w-5 h-5 mr-2" /> },
    { id: 'classifications', label: 'Classifications', icon: <Layers className="w-5 h-5 mr-2" /> },
    { id: 'glossary', label: 'Glossary', icon: <Languages className="w-5 h-5 mr-2" /> }
  ];

  return (
    <div className={`${darkMode ? 'dark' : ''} min-h-screen transition-colors duration-200`}>
      <style dangerouslySetInnerHTML={{__html: `
        .perspective-1000 { perspective: 1000px; }
        .transform-style-3d { transform-style: preserve-3d; }
        .backface-hidden { backface-visibility: hidden; }
        .rotate-y-180 { transform: rotateY(180deg); }
      `}} />
      
      <div className="min-h-screen bg-slate-50 dark:bg-slate-900 text-slate-800 dark:text-slate-200 font-sans">
        
        {/* Header */}
        <header className="bg-white dark:bg-slate-800 shadow-sm sticky top-0 z-10">
          <div className="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-4 flex justify-between items-center">
            <div className="flex items-center space-x-3">
              <div className="bg-indigo-600 p-2 rounded-lg text-white">
                <BookMarked className="w-6 h-6" />
              </div>
              <h1 className="text-xl sm:text-2xl font-bold bg-clip-text text-transparent bg-gradient-to-r from-indigo-600 to-blue-500 dark:from-indigo-400 dark:to-blue-300">
                'Ulum al-Hadith
              </h1>
            </div>
            <button 
              onClick={() => setDarkMode(!darkMode)}
              className="p-2 rounded-full hover:bg-slate-100 dark:hover:bg-slate-700 text-slate-600 dark:text-slate-300 transition-colors focus:outline-none focus:ring-2 focus:ring-indigo-500"
              aria-label="Toggle Dark Mode"
            >
              {darkMode ? <Sun className="w-5 h-5" /> : <Moon className="w-5 h-5" />}
            </button>
          </div>
        </header>

        {/* Main Content */}
        <main className="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
          
          {/* Navigation Tabs */}
          <div className="flex overflow-x-auto space-x-2 pb-4 mb-6 scrollbar-hide border-b border-slate-200 dark:border-slate-700">
            {tabs.map((tab) => (
              <button
                key={tab.id}
                onClick={() => setActiveTab(tab.id)}
                className={`flex items-center px-4 py-3 rounded-t-lg whitespace-nowrap text-sm font-medium transition-colors border-b-2 ${
                  activeTab === tab.id
                    ? 'border-indigo-600 text-indigo-700 dark:text-indigo-400 dark:border-indigo-400 bg-indigo-50 dark:bg-indigo-900/20'
                    : 'border-transparent text-slate-500 hover:text-slate-700 hover:bg-slate-100 dark:text-slate-400 dark:hover:text-slate-200 dark:hover:bg-slate-800'
                }`}
              >
                {tab.icon}
                {tab.label}
              </button>
            ))}
          </div>

          {/* Content Area */}
          <div className="bg-white dark:bg-slate-800 rounded-2xl shadow-sm border border-slate-200 dark:border-slate-700 p-6 sm:p-8">
            
            {/* 1. Basics Tab */}
            {activeTab === 'basics' && (
              <div className="space-y-8 animate-in fade-in duration-500">
                <section>
                  <h2 className="text-2xl font-bold text-slate-900 dark:text-white mb-4">What Is Hadith?</h2>
                  <p className="text-lg leading-relaxed text-slate-600 dark:text-slate-300 mb-4">
                    A <strong>Hadith (الحديث)</strong> is a report about the sayings, actions, approvals, or descriptions of Prophet Muhammad ﷺ. It helps Muslims understand the teachings of Islam and how to practise them in daily life.
                  </p>
                  <div className="bg-amber-50 dark:bg-amber-900/20 border-l-4 border-amber-500 p-4 rounded-r-lg">
                    <p className="text-amber-800 dark:text-amber-200 text-sm">
                      <strong>Important:</strong> Not every statement attributed to the Prophet is authentic. Scholars developed special methods to examine and verify Hadith before accepting them. This science is called <strong>'Ulum al-Hadith (علوم الحديث)</strong>.
                    </p>
                  </div>
                </section>

                <hr className="border-slate-100 dark:border-slate-700" />

                <section>
                  <h2 className="text-2xl font-bold text-slate-900 dark:text-white mb-6">The Two Main Components</h2>
                  
                  <div className="grid md:grid-cols-2 gap-6">
                    <div className="bg-indigo-50 dark:bg-slate-700/50 p-6 rounded-xl border border-indigo-100 dark:border-slate-600">
                      <h3 className="text-xl font-bold text-indigo-700 dark:text-indigo-400 mb-2 flex items-center">
                        <span className="bg-indigo-200 dark:bg-indigo-900 text-indigo-800 dark:text-indigo-300 w-8 h-8 rounded-full inline-flex items-center justify-center mr-3 text-sm">1</span>
                        Sanad (السند)
                      </h3>
                      <p className="text-slate-700 dark:text-slate-300">
                        The <strong>Chain of Narrators</strong>. It is the chain of people who transmitted a Hadith from one person to another. It helps scholars investigate where a report came from and whether its transmission is reliable.
                      </p>
                    </div>

                    <div className="bg-emerald-50 dark:bg-slate-700/50 p-6 rounded-xl border border-emerald-100 dark:border-slate-600">
                      <h3 className="text-xl font-bold text-emerald-700 dark:text-emerald-400 mb-2 flex items-center">
                        <span className="bg-emerald-200 dark:bg-emerald-900 text-emerald-800 dark:text-emerald-300 w-8 h-8 rounded-full inline-flex items-center justify-center mr-3 text-sm">2</span>
                        Matn (المتن)
                      </h3>
                      <p className="text-slate-700 dark:text-slate-300">
                        The <strong>Text of the Hadith</strong>. It is the actual text or content. It contains the reported saying, action, approval, or description of the Prophet ﷺ.
                      </p>
                    </div>
                  </div>
                </section>
              </div>
            )}

            {/* 2. Verification Tab */}
            {activeTab === 'verification' && (
              <div className="space-y-10 animate-in fade-in duration-500">
                <section>
                  <h2 className="text-2xl font-bold text-slate-900 dark:text-white mb-6">How Do Scholars Verify Hadith?</h2>
                  <p className="mb-6 text-slate-600 dark:text-slate-300">
                    Hadith scholars (<em>Muhaddithun</em>) examine the chain of narrators and the text of a report. They study narrator biographies (<em>'Ilm al-Rijal</em>) and investigate three important areas:
                  </p>
                  
                  <div className="grid md:grid-cols-3 gap-4">
                    <div className="bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 p-5 rounded-xl">
                      <h4 className="font-bold text-lg mb-2 text-blue-600 dark:text-blue-400">'Adalah (العدالة)</h4>
                      <p className="text-sm text-slate-600 dark:text-slate-400"><strong>Narrator Trustworthiness.</strong> Scholars study if each narrator has required integrity, upright character, honesty, and a good reputation.</p>
                    </div>
                    <div className="bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 p-5 rounded-xl">
                      <h4 className="font-bold text-lg mb-2 text-blue-600 dark:text-blue-400">Dabt (الضبط)</h4>
                      <p className="text-sm text-slate-600 dark:text-slate-400"><strong>Narrator Precision.</strong> Examines whether narrators accurately remember, record, and transmit what they heard. Honesty alone isn't enough; they must have a strong memory.</p>
                    </div>
                    <div className="bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 p-5 rounded-xl">
                      <h4 className="font-bold text-lg mb-2 text-blue-600 dark:text-blue-400">Ittisal al-Sanad</h4>
                      <p className="text-sm text-slate-600 dark:text-slate-400"><strong>Continuity of the Chain.</strong> Ensures the chain is connected and each narrator directly received the report from the preceding narrator.</p>
                    </div>
                  </div>
                </section>

                <hr className="border-slate-100 dark:border-slate-700" />

                <section>
                  <h2 className="text-2xl font-bold text-slate-900 dark:text-white mb-6">The 5 Criteria of Sahih Hadith</h2>
                  <p className="mb-6 text-slate-600 dark:text-slate-300">
                    A <strong>Sahih (authentic)</strong> Hadith must fulfill five essential criteria. A narration does not become Sahih simply because its wording sounds correct.
                  </p>
                  
                  <div className="space-y-3">
                    {[
                      { num: 1, title: "Continuous Chain (اتصال السند)", desc: "The chain of narrators is fully connected." },
                      { num: 2, title: "Uprightness of Character (العدالة)", desc: "All narrators possess the required integrity." },
                      { num: 3, title: "Precision and Accuracy (ضبط الرواة)", desc: "All narrators demonstrate the required accuracy in transmitting." },
                      { num: 4, title: "Freedom from Irregularity (عدم الشذوذ)", desc: "No Shudhudh: The report doesn't contradict a stronger, more reliable report." },
                      { num: 5, title: "Freedom from Hidden Defects (عدم العلة)", desc: "No 'Illah: No hidden defect that undermines its authenticity." }
                    ].map((item) => (
                      <div key={item.num} className="flex items-start p-4 bg-white dark:bg-slate-800 border-l-4 border-indigo-500 rounded-r-lg shadow-sm border-y border-r border-slate-100 dark:border-slate-700">
                        <div className="flex-shrink-0 bg-indigo-100 dark:bg-indigo-900 text-indigo-700 dark:text-indigo-300 rounded-full w-8 h-8 flex items-center justify-center font-bold mr-4">
                          {item.num}
                        </div>
                        <div>
                          <h4 className="text-lg font-bold text-slate-800 dark:text-slate-200">{item.title}</h4>
                          <p className="text-slate-600 dark:text-slate-400">{item.desc}</p>
                        </div>
                      </div>
                    ))}
                  </div>
                </section>
              </div>
            )}

            {/* 3. The Six Books Tab */}
            {activeTab === 'books' && (
              <div className="space-y-6 animate-in fade-in duration-500">
                <div className="flex items-center space-x-3 mb-4">
                  <Library className="w-8 h-8 text-indigo-600 dark:text-indigo-400" />
                  <h2 className="text-2xl font-bold text-slate-900 dark:text-white">Kutub al-Sittah (الْكُتُبُ السِّتَّةُ)</h2>
                </div>
                <p className="text-lg text-slate-600 dark:text-slate-300 mb-6">
                  <strong>Kutub al-Sittah</strong> means "The Six Books". It refers to six major Hadith collections widely recognised in Sunni Islam, compiled by famous scholars who recorded reports about Prophet Muhammad ﷺ.
                </p>

                <div className="overflow-x-auto rounded-xl border border-slate-200 dark:border-slate-700 shadow-sm">
                  <table className="w-full text-left text-sm whitespace-nowrap">
                    <thead className="bg-slate-50 dark:bg-slate-700/50 text-slate-700 dark:text-slate-200">
                      <tr>
                        <th className="px-6 py-4 font-bold border-b border-slate-200 dark:border-slate-600">No.</th>
                        <th className="px-6 py-4 font-bold border-b border-slate-200 dark:border-slate-600">Collection</th>
                        <th className="px-6 py-4 font-bold border-b border-slate-200 dark:border-slate-600">Scholar</th>
                        <th className="px-6 py-4 font-bold border-b border-slate-200 dark:border-slate-600">Birth - Death</th>
                        <th className="px-6 py-4 font-bold border-b border-slate-200 dark:border-slate-600">Origin</th>
                        <th className="px-6 py-4 font-bold border-b border-slate-200 dark:border-slate-600">Hadiths Count</th>
                      </tr>
                    </thead>
                    <tbody className="bg-white dark:bg-slate-800 divide-y divide-slate-100 dark:divide-slate-700">
                      {sixBooksData.map((book) => (
                        <tr key={book.id} className="hover:bg-slate-50 dark:hover:bg-slate-750 transition-colors">
                          <td className="px-6 py-4 font-medium text-slate-900 dark:text-white">{book.id}</td>
                          <td className="px-6 py-4 font-bold text-indigo-600 dark:text-indigo-400">{book.collection}</td>
                          <td className="px-6 py-4 text-slate-700 dark:text-slate-300">{book.scholar}</td>
                          <td className="px-6 py-4 text-slate-500 dark:text-slate-400">{book.dates}</td>
                          <td className="px-6 py-4 text-slate-500 dark:text-slate-400">{book.origin}</td>
                          <td className="px-6 py-4 text-slate-500 dark:text-slate-400">{book.count}</td>
                        </tr>
                      ))}
                    </tbody>
                  </table>
                </div>
              </div>
            )}

            {/* 4. Classifications Tab */}
            {activeTab === 'classifications' && (
              <div className="space-y-10 animate-in fade-in duration-500">
                <section>
                  <h2 className="text-2xl font-bold text-slate-900 dark:text-white mb-6">The 4 Hadith Classifications</h2>
                  <div className="grid sm:grid-cols-2 gap-4">
                    <div className="p-5 bg-green-50 dark:bg-green-900/20 border border-green-200 dark:border-green-800 rounded-xl">
                      <h3 className="text-xl font-bold text-green-800 dark:text-green-400 mb-2">Sahih (صحيح) - Authentic</h3>
                      <p className="text-slate-700 dark:text-slate-300 text-sm">Meets all five criteria of Sahih. Highest level of authenticity.</p>
                    </div>
                    <div className="p-5 bg-blue-50 dark:bg-blue-900/20 border border-blue-200 dark:border-blue-800 rounded-xl">
                      <h3 className="text-xl font-bold text-blue-800 dark:text-blue-400 mb-2">Hasan (حسن) - Good/Acceptable</h3>
                      <p className="text-slate-700 dark:text-slate-300 text-sm">Meets the essential conditions of acceptance, but with a lower level of precision than Sahih.</p>
                    </div>
                    <div className="p-5 bg-orange-50 dark:bg-orange-900/20 border border-orange-200 dark:border-orange-800 rounded-xl">
                      <h3 className="text-xl font-bold text-orange-800 dark:text-orange-400 mb-2">Da'if (ضعيف) - Weak</h3>
                      <p className="text-slate-700 dark:text-slate-300 text-sm">Does not meet one or more required criteria (e.g., disconnected chain, poor memory). <em>Not automatically fabricated.</em></p>
                    </div>
                    <div className="p-5 bg-red-50 dark:bg-red-900/20 border border-red-200 dark:border-red-800 rounded-xl">
                      <h3 className="text-xl font-bold text-red-800 dark:text-red-400 mb-2">Mawdu' (موضوع) - Fabricated</h3>
                      <p className="text-slate-700 dark:text-slate-300 text-sm">A report invented or falsely attributed to the Prophet ﷺ. Must not be presented as an authentic statement.</p>
                    </div>
                  </div>
                </section>

                <hr className="border-slate-100 dark:border-slate-700" />

                <section className="grid md:grid-cols-2 gap-8">
                  <div>
                    <h3 className="text-xl font-bold text-slate-900 dark:text-white mb-4 flex items-center">
                      <AlertTriangle className="w-5 h-5 mr-2 text-red-500" />
                      Reasons for Fabrication
                    </h3>
                    <ul className="space-y-3 text-slate-700 dark:text-slate-300">
                      <li className="flex items-start"><CheckCircle className="w-5 h-5 mr-2 text-indigo-500 shrink-0 mt-0.5" /> <span><strong>Political Motives:</strong> To support a ruler or political cause.</span></li>
                      <li className="flex items-start"><CheckCircle className="w-5 h-5 mr-2 text-indigo-500 shrink-0 mt-0.5" /> <span><strong>Sectarian/Doctrinal:</strong> To support own beliefs or groups.</span></li>
                      <li className="flex items-start"><CheckCircle className="w-5 h-5 mr-2 text-indigo-500 shrink-0 mt-0.5" /> <span><strong>Tribal/Ethnic Pride:</strong> To praise own tribe over others.</span></li>
                      <li className="flex items-start"><CheckCircle className="w-5 h-5 mr-2 text-indigo-500 shrink-0 mt-0.5" /> <span><strong>Personal Gain:</strong> For money, influence, or popularity.</span></li>
                      <li className="flex items-start"><CheckCircle className="w-5 h-5 mr-2 text-indigo-500 shrink-0 mt-0.5" /> <span><strong>Misguided Religious Zeal:</strong> Inventing reports to encourage good deeds (still unacceptable).</span></li>
                    </ul>
                  </div>

                  <div className="bg-slate-50 dark:bg-slate-700/30 p-6 rounded-xl border border-slate-200 dark:border-slate-600">
                    <h3 className="text-xl font-bold text-slate-900 dark:text-white mb-4 flex items-center">
                      <Search className="w-5 h-5 mr-2 text-blue-500" />
                      Social Media Verification
                    </h3>
                    <p className="text-sm text-slate-600 dark:text-slate-400 mb-4">5 Steps before forwarding a Hadith:</p>
                    <ol className="list-decimal list-inside space-y-2 text-slate-700 dark:text-slate-300 font-medium mb-6">
                      <li>Pause</li>
                      <li>Find the Original Source</li>
                      <li>Check Its Grading</li>
                      <li>Cross-Check the Information</li>
                      <li>Decide What to Do</li>
                    </ol>
                    <div className="text-sm bg-white dark:bg-slate-800 p-3 rounded border border-slate-200 dark:border-slate-600">
                      <strong>Recommended Tools:</strong><br />
                      <a href="https://dorar.net/" target="_blank" rel="noopener noreferrer" className="text-indigo-600 dark:text-indigo-400 hover:underline">dorar.net</a> (English) or <a href="https://semakhadis.com/" target="_blank" rel="noopener noreferrer" className="text-indigo-600 dark:text-indigo-400 hover:underline">semakhadis.com</a> (Malay)
                    </div>
                  </div>
                </section>
              </div>
            )}

            {/* 5. Glossary Tab */}
            {activeTab === 'glossary' && (
              <div className="space-y-6 animate-in fade-in duration-500">
                <div className="text-center max-w-2xl mx-auto mb-10">
                  <h2 className="text-3xl font-bold text-slate-900 dark:text-white mb-4">Interactive Glossary</h2>
                  <p className="text-lg text-slate-600 dark:text-slate-400">
                    Tap or click on any term to flip the card and reveal its definition. A great way to test your memory before exams!
                  </p>
                </div>

                <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
                  {glossaryTerms.map((item, index) => (
                    <Flashcard key={index} term={item.term} definition={item.definition} />
                  ))}
                </div>
              </div>
            )}

          </div>
        </main>
        
        {/* Footer */}
        <footer className="text-center py-8 text-slate-500 dark:text-slate-400 text-sm mt-8 border-t border-slate-200 dark:border-slate-700">
          <p>Created for Grade 9 Islamic Studies Revision • 'Ulum al-Hadith</p>
        </footer>
      </div>
    </div>
  );
}
