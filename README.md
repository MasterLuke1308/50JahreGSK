export default function GSKWebsite() { const React = window.React; const { useState, useEffect } = React;

const QUESTIONS = [ "Wie war die Schule früher?", "Was war damals anders als heute?", "Welche Erinnerungen haben Sie an die Schule?", "Wie fanden Sie die Lehrerinnen und Lehrer?", "Was war Ihr schönstes Erlebnis an der Schule?", "Welche Fächer mochten Sie früher am meisten?", "Gab es besondere Regeln an der Schule?", "Wie sah ein normaler Schultag aus?", "Welche Aktivitäten oder Ausflüge gab es?", "Wie war die Stimmung unter den Schülerinnen und Schülern?", "Gab es damals schon Computer oder moderne Technik?", "Welche Traditionen gab es an der Schule?", "Was würden Sie heutigen Schülerinnen und Schülern mitgeben?", "Welche Veränderungen an der Schule finden Sie gut?", "Was verbinden Sie heute mit der GSK?", ];

const ADMIN_USERNAME = "GSK 50 Jahre"; const ADMIN_PASSWORD = "GSK 50 Jahre";

const [mode, setMode] = useState(null); const [guestName, setGuestName] = useState(""); const [adminUser, setAdminUser] = useState(""); const [adminPass, setAdminPass] = useState(""); const [answers, setAnswers] = useState({}); const [savedAnswers, setSavedAnswers] = useState([]); const [submitted, setSubmitted] = useState(false); const [adminError, setAdminError] = useState(false);

useEffect(() => { const data = localStorage.getItem("gsk_answers"); if (data) { setSavedAnswers(JSON.parse(data)); } }, []);

const saveGuestAnswers = () => { if (!guestName.trim()) { alert("Bitte Namen eingeben."); return; }

const entry = {
  id: Date.now(),
  name: guestName,
  date: new Date().toLocaleString("de-DE"),
  answers,
};

const updated = [...savedAnswers, entry];
setSavedAnswers(updated);
localStorage.setItem("gsk_answers", JSON.stringify(updated));
setSubmitted(true);

};

const loginAdmin = () => { if ( adminUser === ADMIN_USERNAME && adminPass === ADMIN_PASSWORD ) { setMode("admin"); setAdminError(false); } else { setAdminError(true); } };

const resetWebsite = () => { setMode(null); setGuestName(""); setAdminUser(""); setAdminPass(""); setAnswers({}); setSubmitted(false); };

if (!mode) { return ( <div className="min-h-screen flex items-center justify-center p-6 bg-cover bg-center bg-fixed" style={{ backgroundColor: '#f7f2ea', backgroundImage: "linear-gradient(rgba(247,242,234,0.92), rgba(247,242,234,0.92)), url('https://images.unsplash.com/photo-1519452575417-564c1401ecc0?q=80&w=1600&auto=format&fit=crop')", }} > <div className="bg-white/80 backdrop-blur-sm border border-[#ead8bf] rounded-[40px] shadow-2xl p-8 w-full max-w-2xl"> <h1 className="text-4xl font-bold text-center text-[#8b1e1e] mb-2"> 50 Jahre Gesamtschule Konradsdorf – Fragen & Interview </h1>

<div className="w-32 h-[2px] bg-[#8b1e1e] mx-auto mb-6"></div>

      <p className="text-center text-gray-600 mb-8 text-lg leading-relaxed">
        Interview-Projekt der Gesamtschule Konradsdorf – Klasse 7RB
      </p>

      <div className="grid md:grid-cols-2 gap-8">
        <div className="border rounded-2xl p-5 bg-gray-50">
          <h2 className="text-2xl font-semibold mb-4 text-gray-800">
            Als Gast teilnehmen
          </h2>

          <input
            type="text"
            placeholder="Ihr Name"
            value={guestName}
            onChange={(e) => setGuestName(e.target.value)}
            className="w-full border rounded-xl p-3 mb-4"
          />

          <button
            onClick={() => {
              if (!guestName.trim()) {
                alert("Bitte Namen eingeben.");
                return;
              }
              setMode("guest");
            }}
            className="w-full bg-[#8b1e1e] hover:bg-[#701717] text-white font-semibold py-3 rounded-xl transition"
          >
            Fragen beantworten
          </button>
        </div>

        <div className="border rounded-2xl p-5 bg-gray-50">
          <h2 className="text-2xl font-semibold mb-4 text-gray-800">
            Benutzer Login
          </h2>

          <input
            type="text"
            placeholder="Benutzername"
            value={adminUser}
            onChange={(e) => setAdminUser(e.target.value)}
            className="w-full border rounded-xl p-3 mb-3"
          />

          <input
            type="password"
            placeholder="Passwort"
            value={adminPass}
            onChange={(e) => setAdminPass(e.target.value)}
            className="w-full border rounded-xl p-3 mb-3"
          />

          {adminError && (
            <p className="text-red-500 mb-3">
              Falscher Benutzername oder Passwort.
            </p>
          )}

          <button
            onClick={loginAdmin}
            className="w-full bg-[#8b1e1e] hover:bg-[#701717] text-white font-semibold py-3 rounded-xl transition"
          >
            Als Benutzer anmelden
          </button>
        </div>
      </div>
    </div>
  </div>
);

}

if (mode === "guest") { return ( <div className="min-h-screen bg-gray-100 p-6"> <div className="max-w-3xl mx-auto bg-white rounded-3xl shadow-xl p-8"> <div className="flex justify-between items-center mb-6"> <div> <h1 className="text-3xl font-bold text-[#8b1e1e]"> Interview Fragen </h1> <p className="text-gray-600 mt-1"> Willkommen, {guestName} </p> </div>

<button
          onClick={resetWebsite}
          className="bg-gray-200 hover:bg-gray-300 px-4 py-2 rounded-xl"
        >
          Zurück
        </button>
      </div>

      {!submitted ? (
        <div className="space-y-6">
          {QUESTIONS.map((question, index) => (
            <div key={index} className="border rounded-2xl p-5">
              <h2 className="font-semibold text-lg mb-3 text-gray-800">
                {index + 1}. {question}
              </h2>

              <textarea
                rows="4"
                placeholder="Antwort eingeben..."
                value={answers[index] || ""}
                onChange={(e) =>
                  setAnswers({
                    ...answers,
                    [index]: e.target.value,
                  })
                }
                className="w-full border rounded-xl p-3"
              />
            </div>
          ))}

          <button
            onClick={saveGuestAnswers}
            className="w-full bg-[#8b1e1e] hover:bg-[#701717] text-white font-bold py-4 rounded-2xl text-lg"
          >
            Antworten speichern
          </button>
        </div>
      ) : (
        <div className="text-center py-16">
          <h2 className="text-3xl font-bold text-green-600 mb-4">
            Vielen Dank!
          </h2>
          <p className="text-gray-700 text-lg mb-6">
            Ihre Antworten wurden gespeichert.
          </p>

          <button
            onClick={resetWebsite}
            className="bg-[#8b1e1e] hover:bg-[#701717] text-white px-6 py-3 rounded-2xl"
          >
            Zur Startseite
          </button>
        </div>
      )}
    </div>
  </div>
);

}

if (mode === "admin") { return ( <div className="min-h-screen bg-slate-100 p-6"> <div className="max-w-6xl mx-auto"> <div className="bg-white rounded-3xl shadow-xl p-8 mb-6 flex justify-between items-center"> <div> <h1 className="text-4xl font-bold text-green-700"> Benutzer Bereich </h1> <p className="text-gray-600 mt-2"> Alle gespeicherten Antworten der Besucher </p> </div>

<button
          onClick={resetWebsite}
          className="bg-gray-200 hover:bg-gray-300 px-5 py-3 rounded-2xl"
        >
          Abmelden
        </button>
      </div>

      {savedAnswers.length === 0 ? (
        <div className="bg-white rounded-3xl shadow-xl p-10 text-center text-gray-500 text-lg">
          Noch keine Antworten gespeichert.
        </div>
      ) : (
        <div className="space-y-6">
          {savedAnswers.map((entry) => (
            <div
              key={entry.id}
              className="bg-white rounded-3xl shadow-lg p-8"
            >
              <div className="mb-6 border-b pb-4">
                <h2 className="text-2xl font-bold text-[#8b1e1e]">
                  {entry.name}
                </h2>
                <p className="text-gray-500 mt-1">{entry.date}</p>
              </div>

              <div className="space-y-5">
                {QUESTIONS.map((question, index) => (
                  <div
                    key={index}
                    className="bg-gray-50 rounded-2xl p-5"
                  >
                    <h3 className="font-semibold text-gray-800 mb-2">
                      {index + 1}. {question}
                    </h3>

                    <p className="text-gray-700 whitespace-pre-wrap">
                      {entry.answers[index] || "Keine Antwort"}
                    </p>
                  </div>
                ))}
              </div>
            </div>
          ))}
        </div>
      )}
    </div>
  </div>
);

} }
