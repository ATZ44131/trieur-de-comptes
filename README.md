# creation website

import React, { useMemo, useState } from "react";
npm create vite@latest trieur de comptes
cd trieur de comptes
npm install tailwindcss @tailwindcss/vite
import tailwindcss from '@tailwindcss/vite'
@import "tailwindcss";
npm run dev
// === Helper: read a file as text ===
const readFile = (file) =>
  new Promise((resolve, reject) => {
    const reader = new FileReader();
    reader.onload = () => resolve(reader.result);
    reader.onerror = reject;
    reader.readAsText(file);
  });

// === Helper: parse Instagram JSON export formats (followers / following) ===
function parseInstagramJSON(text) {
  try {
    const json = JSON.parse(text);

    // Some exports wrap the array under specific keys
    const tryExtractUsernames = (arr) => {
      const out = [];
      if (!Array.isArray(arr)) return out;
      for (const item of arr) {
        // Common format: { string_list_data: [{ value: "username", href, timestamp }] }
        if (item && item.string_list_data && Array.isArray(item.string_list_data)) {
          for (const s of item.string_list_data) {
            if (s && typeof s.value === "string") out.push(s.value.toLowerCase());
          }
          continue;
        }
        // Some variants: direct username string
        if (typeof item === "string") out.push(item.toLowerCase());
        // Or { value: "username" }
        if (item && typeof item.value === "string") out.push(item.value.toLowerCase());
        // Or { username: "..." }
        if (item && typeof item.username === "string") out.push(item.username.toLowerCase());
        // Or { title: "username" } (older meta export)
        if (item && typeof item.title === "string") out.push(item.title.toLowerCase());
      }
      return out;
    };

    // Known keys in IG exports
    const candidateArrays = [
      json,
      json?.relationships_following,
      json?.relationships_followers,
      json?.followers,
      json?.following,
      json?.accounts_followed,
      json?.data,
      json?.users,
      json?.list,
    ].filter(Boolean);

    for (const arr of candidateArrays) {
      const names = tryExtractUsernames(arr);
      if (names.length) return [...new Set(names)].sort();
    }

    // Some exports nest arrays deeper – do a shallow scan of object values
    if (typeof json === "object" && json) {
      for (const v of Object.values(json)) {
        const names = tryExtractUsernames(v);
        if (names.length) return [...new Set(names)].sort();
      }
    }

    return [];
  } catch (e) {
    return [];
  }
}

// === Helper: parse plain text / CSV lists pasted by user ===
function parseLooseText(text) {
  if (!text) return [];
  // Remove URLs, @, spaces; split by non-alphanum underscore dot
  const cleaned = text
    .replace(/https?:\/\/[^\s]+/g, " ")
    .replace(/@/g, " ")
    .toLowerCase();
  const tokens = cleaned.split(/[^a-z0-9_.]+/i).filter(Boolean);
  return [...new Set(tokens)].sort();
}

function useMutuals(following, followers) {
  return useMemo(() => {
    const setFollowing = new Set(following);
    const setFollowers = new Set(followers);

    const mutuals = following.filter((u) => setFollowers.has(u));
    const notMutual_following = following.filter((u) => !setFollowers.has(u));
    const notMutual_followers = followers.filter((u) => !setFollowing.has(u));

    return {
      mutuals: [...new Set(mutuals)].sort(),
      notMutualFollowing: [...new Set(notMutual_following)].sort(), // you follow them, they don't follow back
      notMutualFollowers: [...new Set(notMutual_followers)].sort(), // they follow you, you don't follow back
    };
  }, [following, followers]);
}

function CounterPill({ label, count }) {
  return (
    <span className="inline-flex items-center rounded-full border px-3 py-1 text-sm font-medium">
      {label}: <span className="ml-1 tabular-nums">{count}</span>
    </span>
  );
}

function Section({ title, items, hint }) {
  const [q, setQ] = useState("");
  const filtered = useMemo(() => {
    const s = q.trim().toLowerCase();
    if (!s) return items;
    return items.filter((u) => u.includes(s));
  }, [q, items]);

  const downloadCSV = () => {
    const header = "username\n";
    const csv = header + filtered.map((u) => `${u}\n`).join("");
    const blob = new Blob([csv], { type: "text/csv" });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = `${title.replace(/\s+/g, "_").toLowerCase()}.csv`;
    document.body.appendChild(a);
    a.click();
    URL.revokeObjectURL(url);
    a.remove();
  };

  return (
    <div className="bg-white rounded-2xl shadow p-5 flex flex-col gap-3">
      <div className="flex items-center justify-between gap-3">
        <h3 className="text-lg font-semibold">{title}</h3>
        <div className="flex items-center gap-2">
          <CounterPill label="Total" count={items.length} />
          <CounterPill label="Filtré" count={filtered.length} />
          <button onClick={downloadCSV} className="rounded-xl border px-3 py-1 text-sm hover:bg-gray-50">
            Exporter CSV
          </button>
        </div>
      </div>
      {hint && <p className="text-sm text-gray-600">{hint}</p>}
      <input
        className="w-full rounded-xl border px-3 py-2 focus:outline-none focus:ring"
        placeholder="Rechercher un @utilisateur…"
        value={q}
        onChange={(e) => setQ(e.target.value)}
      />
      <ul className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-2 max-h-80 overflow-auto pr-1">
        {filtered.map((u) => (
          <li key={u} className="rounded-xl border px-3 py-2 text-sm truncate">
            @{u}
          </li>
        ))}
        {!filtered.length && (
          <li className="text-sm text-gray-500 italic">Aucun résultat.</li>
        )}
      </ul>
    </div>
  );
}

function DropZone({ label, onParsed, accept = ".json,.txt,.csv" }) {
  const [drag, setDrag] = useState(false);

  const onFiles = async (files) => {
    const all = [];
    for (const f of files) {
      const text = await readFile(f);
      const asJson = parseInstagramJSON(text);
      const asText = parseLooseText(text);
      const chosen = asJson.length ? asJson : asText;
      if (chosen.length) all.push(...chosen);
    }
    onParsed([...new Set(all)].sort());
  };

  return (
    <div
      onDragOver={(e) => {
        e.preventDefault();
        setDrag(true);
      }}
      onDragLeave={() => setDrag(false)}
      onDrop={(e) => {
        e.preventDefault();
        setDrag(false);
        const files = Array.from(e.dataTransfer.files || []);
        onFiles(files);
      }}
      className={`rounded-2xl border-2 border-dashed p-5 transition ${
        drag ? "border-black bg-gray-50" : "border-gray-300"
      }`}
    >
      <p className="font-medium">{label}</p>
      <p className="text-sm text-gray-600 mt-1">
        Glissez-déposez vos fichiers (.json de l'export Instagram, .txt ou .csv), ou utilisez le bouton ci‑dessous.
      </p>
      <input
        type="file"
        accept={accept}
        multiple
        onChange={async (e) => {
          const files = Array.from(e.target.files || []);
          await onFiles(files);
          e.currentTarget.value = ""; // reset
        }}
        className="mt-3"
      />
    </div>
  );
}

export default function App() {
  const [followers, setFollowers] = useState([]); // they follow you
  const [following, setFollowing] = useState([]); // you follow them

  const { mutuals, notMutualFollowing, notMutualFollowers } = useMutuals(
    following,
    followers
  );

  const loadFromClipboard = async (target) => {
    try {
      const text = await navigator.clipboard.readText();
      const parsed = parseInstagramJSON(text);
      const list = parsed.length ? parsed : parseLooseText(text);
      if (target === "followers") setFollowers(list);
      if (target === "following") setFollowing(list);
    } catch (e) {
      alert("Impossible de lire le presse‑papiers : permissions refusées.");
    }
  };

  const resetAll = () => {
    setFollowers([]);
    setFollowing([]);
  };

  return (
    <div className="min-h-screen bg-gradient-to-b from-gray-50 to-white text-gray-900">
      <div className="max-w-6xl mx-auto px-4 py-10">
        <header className="mb-8">
          <h1 className="text-3xl sm:text-4xl font-bold tracking-tight">Tri des comptes Instagram : Mutuels vs Non‑mutuels</h1>
          <p className="text-gray-700 mt-2 max-w-3xl">
            Ce mini‑site fonctionne 100% côté navigateur : importez vos listes <strong>Followers</strong> et
            <strong> Following</strong> (via l’export « Télécharger vos informations » d’Instagram, ou en collant du texte), puis obtenez
            des catégories claires : <em>mutuels</em>, <em>vous les suivez mais ils ne vous suivent pas</em>, et <em>ils vous suivent mais vous ne les suivez pas</em>.
          </p>
          <div className="mt-4 flex flex-wrap items-center gap-2">
            <button onClick={resetAll} className="rounded-xl border px-3 py-1 text-sm hover:bg-gray-50">Réinitialiser</button>
            <span className="text-xs text-gray-500">Vie privée : les données ne quittent jamais votre appareil.</span>
          </div>
        </header>

        <section className="grid grid-cols-1 lg:grid-cols-2 gap-6 mb-10">
          <div className="bg-white rounded-2xl shadow p-5 flex flex-col gap-4">
            <h2 className="text-xl font-semibold">1) Importer vos <span className="underline">Followers</span></h2>
            <DropZone label="Déposez les fichiers liés à vos Followers (ex: followers_1.json)" onParsed={setFollowers} />
            <div className="flex items-center gap-2">
              <button onClick={() => loadFromClipboard("followers")} className="rounded-xl border px-3 py-1 text-sm hover:bg-gray-50">Coller depuis le presse‑papiers</button>
              <span className="text-sm text-gray-600">ou collez du texte/CSV/JSON exporté.</span>
            </div>
            <div className="text-sm text-gray-700">Chargés : <span className="font-semibold">{followers.length}</span></div>
          </div>

          <div className="bg-white rounded-2xl shadow p-5 flex flex-col gap-4">
            <h2 className="text-xl font-semibold">2) Importer vos <span className="underline">Following</span></h2>
            <DropZone label="Déposez les fichiers liés à vos Following (ex: following.json)" onParsed={setFollowing} />
            <div className="flex items-center gap-2">
              <button onClick={() => loadFromClipboard("following")} className="rounded-xl border px-3 py-1 text-sm hover:bg-gray-50">Coller depuis le presse‑papiers</button>
              <span className="text-sm text-gray-600">ou collez du texte/CSV/JSON exporté.</span>
            </div>
            <div className="text-sm text-gray-700">Chargés : <span className="font-semibold">{following.length}</span></div>
          </div>
        </section>

        <section className="grid grid-cols-1 lg:grid-cols-3 gap-6">
          <Section
            title="Mutuels (vous vous suivez mutuellement)"
            items={mutuals}
            hint="Intersection entre Following et Followers."
          />
          <Section
            title="Non‑mutuels (vous les suivez, ils ne vous suivent pas)"
            items={notMutualFollowing}
            hint="Comptes que vous suivez sans retour."
          />
          <Section
            title="Fans potentiels (ils vous suivent, vous ne les suivez pas)"
            items={notMutualFollowers}
            hint="Utile pour décider qui suivre en retour."
          />
        </section>

        <footer className="mt-10 text-sm text-gray-500">
          <p>
            ⚠️ Remarque : pour respecter les Conditions d’utilisation d’Instagram, évitez toute automatisation agressive. Ce site ne
            se connecte pas à votre compte et n’effectue aucun scraping : il traite uniquement des listes fournies par vous.
          </p>
        </footer>
      </div>
    </div>
  );
}

