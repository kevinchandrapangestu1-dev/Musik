{
  "name": "undangan-pernikahan",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  },
  "dependencies": {
    "@google/genai": "^1.0.0",
    "@supabase/supabase-js": "^2.45.0",
    "framer-motion": "^11.0.0",
    "lucide-react": "^0.450.0",
    "next": "15.0.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0"
  }
}
import type { Metadata } from "next";
import { Cormorant_Garamond, Plus_Jakarta_Sans } from "next/font/google";
import "./globals.css";

const cormorant = Cormorant_Garamond({
  subsets: ["latin"],
  weight: ["400", "500", "600", "700"],
  variable: "--font-serif",
});

const jakarta = Plus_Jakarta_Sans({
  subsets: ["latin"],
  weight: ["300", "400", "500", "600"],
  variable: "--font-sans",
});

export const metadata: Metadata = {
  title: "The Wedding of Kevin & Safinatunnajah",
  description: "Undangan Pernikahan Digital Adat Jawa & Islami",
};

export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <html lang="id" className="scroll-smooth">
      <body
        className={`${cormorant.variable} ${jakarta.variable} font-sans bg-[#FAF7F2] text-[#2B2623] antialiased selection:bg-[#C5A880]/25`}
      >
        {children}
      </body>
    </html>
  );
}
import { NextResponse } from "next/server";
import { GoogleGenAI } from "@google/genai";

const ai = new GoogleGenAI({ apiKey: process.env.GEMINI_API_KEY });

export async function POST(request: Request) {
  try {
    const { message, senderName } = await request.json();

    if (!message || message.trim().length < 3) {
      return NextResponse.json(
        { error: "Tulis sedikit kata kunci ucapan terlebih dahulu." },
        { status: 400 }
      );
    }

    const prompt = `
      Ubah dan perindah draf ucapan selamat pernikahan berikut dari tamu bernama "${senderName || "Tamu"}" menjadi ucapan pernikahan bernuansa Islami yang hangat, tulus, elegan, dan puitis dalam Bahasa Indonesia.

      Aturan:
      - Maksimal 2 hingga 3 kalimat saja agar rapi dibaca di kartu ucapan.
      - Sisipkan doa keberkahan (seperti sakinah, mawaddah, warahmah) secara natural jika relevan.
      - Langsung berikan hasil teks ucapannya saja tanpa tanda kutip, tanpa pembuka, dan tanpa penjelasan tambahan.

      Draf ucapan asli: "${message}"
    `;

    const response = await ai.models.generateContent({
      model: "gemini-2.5-flash",
      contents: prompt,
    });

    const paraphrasedText = response.text?.trim() || message;

    return NextResponse.json({ paraphrased: paraphrasedText });
  } catch (error) {
    console.error("AI Paraphrase Error:", error);
    return NextResponse.json(
      { error: "Gagal memproses ucapan dengan AI. Silakan coba lagi." },
      { status: 500 }
    );
  }
}
import { NextResponse } from "next/server";
import { supabase } from "@/lib/supabase";

export async function GET() {
  const { data, error } = await supabase
    .from("wedding_wishes")
    .select("*")
    .order("created_at", { ascending: false });

  if (error) {
    return NextResponse.json({ error: error.message }, { status: 500 });
  }

  return NextResponse.json({ wishes: data });
}

export async function POST(request: Request) {
  try {
    const { name, attendance, guestCount, message } = await request.json();

    if (!name?.trim() || !message?.trim()) {
      return NextResponse.json(
        { error: "Nama dan ucapan wajib diisi." },
        { status: 400 }
      );
    }

    const { data, error } = await supabase
      .from("wedding_wishes")
      .insert([
        {
          name: name.trim(),
          attendance,
          guest_count: attendance === "Hadir" ? Number(guestCount) || 1 : 0,
          message: message.trim(),
        },
      ])
      .select()
      .single();

    if (error) {
      return NextResponse.json({ error: error.message }, { status: 500 });
    }

    return NextResponse.json({ wish: data });
  } catch {
    return NextResponse.json(
      { error: "Gagal menyimpan data ke server." },
      { status: 500 }
    );
  }
}
"use client";

import { motion } from "framer-motion";

export function GununganDivider({ className = "" }: { className?: string }) {
  return (
    <div className={`flex items-center justify-center gap-4 ${className}`}>
      <span className="h-px flex-1 max-w-[90px] bg-gradient-to-r from-transparent to-[#C5A880]" />
      <motion.svg
        width="36"
        height="44"
        viewBox="0 0 36 44"
        fill="none"
        xmlns="http://www.w3.org/2000/svg"
        initial={{ opacity: 0.75, scale: 0.96 }}
        whileInView={{ opacity: 1, scale: 1 }}
        viewport={{ once: true }}
        transition={{ duration: 0.7 }}
        className="text-[#9E7B4F] shrink-0"
        aria-hidden="true"
      >
        <path
          d="M18 3C13.5 11 8 18.5 5.5 27.5C4.2 32.2 6.5 36.5 11 38.5H25C29.5 36.5 31.8 32.2 30.5 27.5C28 18.5 22.5 11 18 3Z"
          stroke="currentColor"
          strokeWidth="1.4"
          fill="#F5EFE6"
        />
        <path
          d="M18 11V38.5M12 24C14.5 22 16.5 22 18 24C19.5 22 21.5 22 24 24M10 31C13 29 15.8 29 18 31C20.2 29 23 29 26 31"
          stroke="currentColor"
          strokeWidth="1.1"
          strokeLinecap="round"
        />
        <path
          d="M7 41.5H29"
          stroke="currentColor"
          strokeWidth="1.5"
          strokeLinecap="round"
        />
      </motion.svg>
      <span className="h-px flex-1 max-w-[90px] bg-gradient-to-l from-transparent to-[#C5A880]" />
    </div>
  );
}
"use client";

import { useEffect, useState } from "react";

interface TimeLeft {
  days: number;
  hours: number;
  minutes: number;
  seconds: number;
}

export default function CountdownTimer({ targetDate }: { targetDate: string }) {
  const [timeLeft, setTimeLeft] = useState<TimeLeft>({
    days: 0,
    hours: 0,
    minutes: 0,
    seconds: 0,
  });

  useEffect(() => {
    const calculateTimeLeft = () => {
      const difference = +new Date(targetDate) - +new Date();
      if (difference > 0) {
        setTimeLeft({
          days: Math.floor(difference / (1000 * 60 * 60 * 24)),
          hours: Math.floor((difference / (1000 * 60 * 60)) % 24),
          minutes: Math.floor((difference / 1000 / 60) % 60),
          seconds: Math.floor((difference / 1000) % 60),
        });
      }
    };

    calculateTimeLeft();
    const timer = setInterval(calculateTimeLeft, 1000);
    return () => clearInterval(timer);
  }, [targetDate]);

  const timeUnits = [
    { label: "Hari", value: timeLeft.days },
    { label: "Jam", value: timeLeft.hours },
    { label: "Menit", value: timeLeft.minutes },
    { label: "Detik", value: timeLeft.seconds },
  ];

  return (
    <div className="grid grid-cols-4 gap-3 sm:gap-5 max-w-md mx-auto">
      {timeUnits.map((item) => (
        <div
          key={item.label}
          className="bg-white/90 backdrop-blur-xs border border-[#DECFA8] rounded-2xl py-4 px-2 text-center shadow-xs"
        >
          <span className="block font-serif text-2xl sm:text-3xl font-semibold text-[#8C6D46]">
            {String(item.value).padStart(2, "0")}
          </span>
          <span className="text-[11px] uppercase tracking-widest text-[#7A7065] mt-1 block">
            {item.label}
          </span>
        </div>
      ))}
    </div>
  );
}
"use client";

import { motion } from "framer-motion";

interface PhotoItem {
  src: string;
  caption: string;
  rotate: number;
  floatY: number;
}

const PHOTOS: PhotoItem[] = [
  {
    src: "/images/prewed-1.jpg",
    caption: "Menuju Satu Ikatan",
    rotate: -4,
    floatY: -6,
  },
  {
    src: "/images/prewed-2.jpg",
    caption: "Langkah Seirama",
    rotate: 3.5,
    floatY: 6,
  },
  {
    src: "/images/prewed-3.jpg",
    caption: "Dalam Ridho-Nya",
    rotate: -2.5,
    floatY: -5,
  },
];

export default function PolaroidGallery() {
  return (
    <div className="grid grid-cols-1 sm:grid-cols-3 gap-6 pt-2">
      {PHOTOS.map((photo, idx) => (
        <motion.figure
          key={photo.src}
          initial={{ opacity: 0, y: 24, rotate: photo.rotate * 1.5 }}
          whileInView={{ opacity: 1, y: 0, rotate: photo.rotate }}
          viewport={{ once: true, amount: 0.2 }}
          animate={{
            y: [0, photo.floatY, 0],
          }}
          transition={{
            opacity: { duration: 0.7, delay: idx * 0.12 },
            y: {
              duration: 4.5 + idx * 0.6,
              repeat: Infinity,
              ease: "easeInOut",
            },
          }}
          whileHover={{ scale: 1.03, rotate: 0, zIndex: 10 }}
          className="bg-white p-3 pb-4 rounded-xl border border-[#E3D8C6] shadow-md transition-shadow hover:shadow-xl cursor-pointer"
        >
          <div className="aspect-[3/4] w-full overflow-hidden rounded-lg bg-[#EFE8DC]">
            <img
              src={photo.src}
              alt={photo.caption}
              className="w-full h-full object-cover"
              loading="lazy"
            />
          </div>
          <figcaption className="mt-3 text-center font-serif italic text-sm text-[#5C4B35]">
            {photo.caption}
          </figcaption>
        </motion.figure>
      ))}
    </div>
  );
}
"use client";

import { useState } from "react";
import { Gift, Copy, Check } from "lucide-react";

interface AccountItem {
  bank: string;
  number: string;
  holder: string;
}

const ACCOUNTS: AccountItem[] = [
  {
    bank: "Bank BNI",
    number: "1234567890",
    holder: "Kevin Chandra Pangestu",
  },
  {
    bank: "Bank Jago",
    number: "9876543210",
    holder: "Safinatunnajah",
  },
];

export default function DigitalGift() {
  const [copiedIndex, setCopiedIndex] = useState<number | null>(null);

  const handleCopy = (accountNumber: string, index: number) => {
    navigator.clipboard.writeText(accountNumber);
    setCopiedIndex(index);
    setTimeout(() => setCopiedIndex(null), 2000);
  };

  return (
    <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
      {ACCOUNTS.map((acc, idx) => (
        <div
          key={acc.bank}
          className="rounded-3xl border border-[#DECFA8] bg-white p-6 text-center space-y-3 shadow-xs"
        >
          <div className="w-9 h-9 rounded-full bg-[#F5EFE6] text-[#8C6D46] flex items-center justify-center mx-auto">
            <Gift className="w-4 h-4" />
          </div>

          <div>
            <p className="text-xs uppercase tracking-widest text-[#8C6D46] font-medium">
              {acc.bank}
            </p>
            <p className="font-serif text-2xl text-[#2B2623] mt-1 tracking-wide">
              {acc.number}
            </p>
            <p className="text-xs text-[#6F655A] mt-0.5">a.n. {acc.holder}</p>
          </div>

          <button
            type="button"
            onClick={() => handleCopy(acc.number, idx)}
            className="inline-flex items-center gap-1.5 px-4 py-2 rounded-full bg-[#F5EFE6] hover:bg-[#EAE0D0] text-[#8C6D46] text-xs font-medium transition cursor-pointer"
          >
            {copiedIndex === idx ? (
              <>
                <Check className="w-3.5 h-3.5 text-emerald-600" />
                Tersalin
              </>
            ) : (
              <>
                <Copy className="w-3.5 h-3.5" />
                Salin Nomor
              </>
            )}
          </button>
        </div>
      ))}
    </div>
  );
}
"use client";

import { useEffect, useRef, useState } from "react";
import { Disc3, Pause, Play } from "lucide-react";

declare global {
  interface Window {
    YT?: {
      Player: new (
        elementId: string,
        options: {
          videoId: string;
          playerVars?: Record<string, number | string>;
          events?: {
            onReady?: (event: { target: YTPlayerInstance }) => void;
            onStateChange?: (event: { data: number; target: YTPlayerInstance }) => void;
          };
        }
      ) => YTPlayerInstance;
      PlayerState?: {
        PLAYING: number;
        PAUSED: number;
        ENDED: number;
      };
    };
    onYouTubeIframeAPIReady?: () => void;
  }
}

interface YTPlayerInstance {
  playVideo: () => void;
  pauseVideo: () => void;
  seekTo: (seconds: number, allowSeekAhead?: boolean) => void;
  getCurrentTime: () => number;
  destroy?: () => void;
}

interface YouTubeSegmentPlayerProps {
  autoStart: boolean;
  videoId?: string;
  startSeconds?: number;
  endSeconds?: number;
  trackTitle?: string;
  artistName?: string;
}

export default function YouTubeSegmentPlayer({
  autoStart,
  videoId = "HpyfxFYVZwk",
  startSeconds = 127, // 02:07
  endSeconds = 155,   // 02:35
  trackTitle = "Pujaningsih (02:07–02:35)",
  artistName = "Wisnu Jaya",
}: YouTubeSegmentPlayerProps) {
  const playerRef = useRef<YTPlayerInstance | null>(null);
  const loopIntervalRef = useRef<number | null>(null);
  const shouldAutoPlayRef = useRef(false);

  const [isReady, setIsReady] = useState(false);
  const [isPlaying, setIsPlaying] = useState(false);

  useEffect(() => {
    const initPlayer = () => {
      if (!window.YT?.Player || playerRef.current) return;

      playerRef.current = new window.YT.Player("yt-audio-only-engine", {
        videoId,
        playerVars: {
          autoplay: 0,
          controls: 0,
          disablekb: 1,
          fs: 0,
          iv_load_policy: 3,
          modestbranding: 1,
          playsinline: 1,
          rel: 0,
          start: startSeconds,
        },
        events: {
          onReady: (event) => {
            setIsReady(true);
            if (shouldAutoPlayRef.current) {
              event.target.seekTo(startSeconds, true);
              event.target.playVideo();
              setIsPlaying(true);
            }
          },
          onStateChange: (event) => {
            const playingState = window.YT?.PlayerState?.PLAYING ?? 1;
            const pausedState = window.YT?.PlayerState?.PAUSED ?? 2;
            const endedState = window.YT?.PlayerState?.ENDED ?? 0;

            if (event.data === playingState) {
              setIsPlaying(true);
            } else if (event.data === pausedState) {
              setIsPlaying(false);
            } else if (event.data === endedState) {
              event.target.seekTo(startSeconds, true);
              event.target.playVideo();
            }
          },
        },
      });
    };

    if (window.YT?.Player) {
      initPlayer();
    } else {
      const prevCallback = window.onYouTubeIframeAPIReady;
      window.onYouTubeIframeAPIReady = () => {
        if (prevCallback) prevCallback();
        initPlayer();
      };

      if (!document.querySelector('script[src="https://www.youtube.com/iframe_api"]')) {
        const tag = document.createElement("script");
        tag.src = "https://www.youtube.com/iframe_api";
        document.body.appendChild(tag);
      }
    }

    return () => {
      if (loopIntervalRef.current) {
        window.clearInterval(loopIntervalRef.current);
      }
      playerRef.current?.destroy?.();
      playerRef.current = null;
    };
  }, [videoId, startSeconds]);

  useEffect(() => {
    if (!autoStart) return;
    shouldAutoPlayRef.current = true;

    if (isReady && playerRef.current) {
      playerRef.current.seekTo(startSeconds, true);
      playerRef.current.playVideo();
      setIsPlaying(true);
    }
  }, [autoStart, isReady, startSeconds]);

  useEffect(() => {
    if (!isPlaying) {
      if (loopIntervalRef.current) {
        window.clearInterval(loopIntervalRef.current);
        loopIntervalRef.current = null;
      }
      return;
    }

    loopIntervalRef.current = window.setInterval(() => {
      const current = playerRef.current?.getCurrentTime?.() ?? 0;
      if (current >= endSeconds || current < startSeconds - 1) {
        playerRef.current?.seekTo(startSeconds, true);
      }
    }, 300);

    return () => {
      if (loopIntervalRef.current) {
        window.clearInterval(loopIntervalRef.current);
      }
    };
  }, [isPlaying, startSeconds, endSeconds]);

  const togglePlayback = () => {
    if (!playerRef.current) return;

    if (isPlaying) {
      playerRef.current.pauseVideo();
      setIsPlaying(false);
    } else {
      const current = playerRef.current.getCurrentTime?.() ?? 0;
      if (current < startSeconds || current >= endSeconds) {
        playerRef.current.seekTo(startSeconds, true);
      }
      playerRef.current.playVideo();
      setIsPlaying(true);
    }
  };

  return (
    <>
      <div
        aria-hidden="true"
        className="fixed bottom-0 left-0 w-px h-px overflow-hidden opacity-0 pointer-events-none"
      >
        <div id="yt-audio-only-engine" />
      </div>

      {autoStart && (
        <button
          type="button"
          onClick={togglePlayback}
          aria-label={isPlaying ? "Jeda musik latar" : "Putar musik latar"}
          className="fixed bottom-5 right-5 z-40 flex items-center gap-2.5 pl-3 pr-4 py-2.5 rounded-full bg-[#231F1C]/90 backdrop-blur-md border border-[#C5A880]/50 text-[#F5E6CC] shadow-lg hover:bg-[#332D29] transition cursor-pointer"
        >
          <Disc3
            className={`w-5 h-5 text-[#D8B98A] ${
              isPlaying ? "animate-spin" : ""
            }`}
            style={{ animationDuration: "4s" }}
          />
          <div className="text-left leading-tight">
            <span className="block text-[11px] font-medium">{trackTitle}</span>
            <span className="block text-[9px] text-[#C5A880]">{artistName}</span>
          </div>
          {isPlaying ? (
            <Pause className="w-3.5 h-3.5 ml-1 text-[#D8B98A]" />
          ) : (
            <Play className="w-3.5 h-3.5 ml-1 text-[#D8B98A]" />
          )}
        </button>
      )}
    </>
  );
}
"use client";

import { useEffect, useState } from "react";
import { Sparkles, Send, CheckCircle2, Clock, User } from "lucide-react";
import { motion, AnimatePresence } from "framer-motion";

interface WishItem {
  id: string;
  name: string;
  attendance: "Hadir" | "Berhalangan";
  guest_count?: number;
  message: string;
  created_at: string;
}

export default function RsvpWishlist() {
  const [name, setName] = useState("");
  const [attendance, setAttendance] = useState<"Hadir" | "Berhalangan">("Hadir");
  const [guestCount, setGuestCount] = useState("1");
  const [message, setMessage] = useState("");
  const [wishes, setWishes] = useState<WishItem[]>([]);

  const [isLoadingWishes, setIsLoadingWishes] = useState(true);
  const [isParaphrasing, setIsParaphrasing] = useState(false);
  const [isSubmitting, setIsSubmitting] = useState(false);
  const [errorMsg, setErrorMsg] = useState("");

  useEffect(() => {
    fetch("/api/wishes")
      .then((res) => res.json())
      .then((data) => {
        if (data.wishes) setWishes(data.wishes);
      })
      .finally(() => setIsLoadingWishes(false));
  }, []);

  const handleParaphrase = async () => {
    if (!message.trim()) {
      setErrorMsg("Tuliskan draf ucapan singkat terlebih dahulu.");
      return;
    }

    setErrorMsg("");
    setIsParaphrasing(true);

    try {
      const res = await fetch("/api/paraphrase", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ message, senderName: name }),
      });

      const data = await res.json();
      if (!res.ok) throw new Error(data.error || "Gagal memproses AI");

      setMessage(data.paraphrased);
    } catch (err: any) {
      setErrorMsg(err.message);
    } finally {
      setIsParaphrasing(false);
    }
  };

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!name.trim() || !message.trim()) return;

    setErrorMsg("");
    setIsSubmitting(true);

    try {
      const res = await fetch("/api/wishes", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ name, attendance, guestCount, message }),
      });

      const data = await res.json();
      if (!res.ok) throw new Error(data.error || "Gagal mengirim ucapan");

      setWishes([data.wish, ...wishes]);
      setName("");
      setMessage("");
    } catch (err: any) {
      setErrorMsg(err.message);
    } finally {
      setIsSubmitting(false);
    }
  };

  const formatDate = (isoDate: string) => {
    return new Date(isoDate).toLocaleDateString("id-ID", {
      day: "numeric",
      month: "short",
      year: "numeric",
      hour: "2-digit",
      minute: "2-digit",
    });
  };

  return (
    <div className="space-y-10">
      <form
        onSubmit={handleSubmit}
        className="bg-white border border-[#DECFA8] rounded-3xl p-6 sm:p-8 shadow-xs space-y-5"
      >
        <div>
          <label className="block text-xs uppercase tracking-wider text-[#6F655A] mb-2">
            Nama Lengkap
          </label>
          <input
            type="text"
            required
            value={name}
            onChange={(e) => setName(e.target.value)}
            placeholder="Masukkan nama Anda"
            className="w-full px-4 py-3 rounded-xl bg-[#FAF7F2] border border-[#E3D8C6] text-sm focus:outline-none focus:border-[#8C6D46] transition"
          />
        </div>

        <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label className="block text-xs uppercase tracking-wider text-[#6F655A] mb-2">
              Konfirmasi Kehadiran
            </label>
            <select
              value={attendance}
              onChange={(e) =>
                setAttendance(e.target.value as "Hadir" | "Berhalangan")
              }
              className="w-full px-4 py-3 rounded-xl bg-[#FAF7F2] border border-[#E3D8C6] text-sm focus:outline-none focus:border-[#8C6D46] transition"
            >
              <option value="Hadir">InsyaAllah Hadir</option>
              <option value="Berhalangan">Maaf, Berhalangan Hadir</option>
            </select>
          </div>

          {attendance === "Hadir" && (
            <div>
              <label className="block text-xs uppercase tracking-wider text-[#6F655A] mb-2">
                Jumlah Tamu
              </label>
              <select
                value={guestCount}
                onChange={(e) => setGuestCount(e.target.value)}
                className="w-full px-4 py-3 rounded-xl bg-[#FAF7F2] border border-[#E3D8C6] text-sm focus:outline-none focus:border-[#8C6D46] transition"
              >
                <option value="1">1 Orang</option>
                <option value="2">2 Orang</option>
              </select>
            </div>
          )}
        </div>

        <div>
          <div className="flex items-center justify-between mb-2">
            <label className="block text-xs uppercase tracking-wider text-[#6F655A]">
              Ucapan &amp; Doa Restu
            </label>

            <button
              type="button"
              onClick={handleParaphrase}
              disabled={isParaphrasing || !message.trim()}
              className="inline-flex items-center gap-1.5 text-xs font-medium px-3 py-1.5 rounded-full bg-[#F5EFE6] text-[#8C6D46] hover:bg-[#EAE0D0] disabled:opacity-50 transition cursor-pointer"
            >
              <Sparkles
                className={`w-3.5 h-3.5 ${isParaphrasing ? "animate-spin" : ""}`}
              />
              {isParaphrasing ? "Memperindah..." : "Perindah dengan AI"}
            </button>
          </div>

          <textarea
            rows={4}
            required
            value={message}
            onChange={(e) => {
              setMessage(e.target.value);
              if (errorMsg) setErrorMsg("");
            }}
            placeholder="Tulis ucapan singkat, lalu tekan 'Perindah dengan AI' untuk merangkai doa yang lebih puitis..."
            className="w-full px-4 py-3 rounded-xl bg-[#FAF7F2] border border-[#E3D8C6] text-sm focus:outline-none focus:border-[#8C6D46] transition resize-none"
          />

          {errorMsg && <p className="text-xs text-red-600 mt-1.5">{errorMsg}</p>}
        </div>

        <button
          type="submit"
          disabled={isSubmitting}
          className="w-full py-3.5 px-6 rounded-xl bg-[#8C6D46] hover:bg-[#735735] text-white text-sm font-medium tracking-wide flex items-center justify-center gap-2 transition shadow-sm cursor-pointer disabled:opacity-60"
        >
          <Send className="w-4 h-4" />
          {isSubmitting ? "Menyimpan..." : "Kirim Konfirmasi & Ucapan"}
        </button>
      </form>

      <div className="space-y-4">
        <h3 className="font-serif text-2xl text-center text-[#2B2623]">
          Doa &amp; Ucapan Tamu ({wishes.length})
        </h3>

        {isLoadingWishes ? (
          <p className="text-center text-xs text-[#7A7065] py-6">
            Memuat untaian doa tamu...
          </p>
        ) : wishes.length === 0 ? (
          <p className="text-center text-xs text-[#7A7065] py-6">
            Jadilah yang pertama mengirimkan doa restu untuk kedua mempelai.
          </p>
        ) : (
          <div className="max-h-[440px] overflow-y-auto space-y-3 pr-1">
            <AnimatePresence initial={false}>
              {wishes.map((item) => (
                <motion.div
                  key={item.id}
                  initial={{ opacity: 0, y: 12 }}
                  animate={{ opacity: 1, y: 0 }}
                  className="bg-white/95 border border-[#E3D8C6] rounded-2xl p-5 space-y-2"
                >
                  <div className="flex items-center justify-between gap-2">
                    <div className="flex items-center gap-2">
                      <div className="w-7 h-7 rounded-full bg-[#F5EFE6] flex items-center justify-center text-[#8C6D46]">
                        <User className="w-3.5 h-3.5" />
                      </div>
                      <span className="font-medium text-sm text-[#2B2623]">
                        {item.name}
                      </span>
                    </div>

                    <span
                      className={`inline-flex items-center gap-1 text-[11px] px-2.5 py-0.5 rounded-full font-medium ${
                        item.attendance === "Hadir"
                          ? "bg-emerald-50 text-emerald-700 border border-emerald-200"
                          : "bg-stone-100 text-stone-600 border border-stone-200"
                      }`}
                    >
                      <CheckCircle2 className="w-3 h-3" />
                      {item.attendance}
                    </span>
                  </div>

                  <p className="text-sm text-[#4D453D] leading-relaxed pl-9">
                    “{item.message}”
                  </p>

                  <div className="flex items-center gap-1 text-[11px] text-[#8A7F72] pl-9">
                    <Clock className="w-3 h-3" />
                    <span>{formatDate(item.created_at)}</span>
                  </div>
                </motion.div>
              ))}
            </AnimatePresence>
          </div>
        )}
      </div>
    </div>
  );
}
"use client";

import { useState } from "react";
import { motion, AnimatePresence } from "framer-motion";
import {
  MapPin,
  Calendar,
  Clock,
  MailOpen,
  ExternalLink,
  Sparkles,
} from "lucide-react";
import CountdownTimer from "@/components/CountdownTimer";
import DigitalGift from "@/components/DigitalGift";
import PolaroidGallery from "@/components/PolaroidGallery";
import RsvpWishlist from "@/components/RsvpWishlist";
import YouTubeSegmentPlayer from "@/components/YouTubeSegmentPlayer";
import { GununganDivider } from "@/components/GununganOrnament";

const sectionReveal = {
  hidden: { opacity: 0, y: 26 },
  visible: {
    opacity: 1,
    y: 0,
    transition: { duration: 0.8, ease: "easeOut" },
  },
};

export default function WeddingInvitationPage() {
  const [isOpened, setIsOpened] = useState(false);

  return (
    <main className="min-h-screen bg-[#FAF7F2] text-[#2B2623] relative overflow-x-hidden">
      {/* Pemutar Audio YouTube (02:07 - 02:35) tanpa bingkai video */}
      <YouTubeSegmentPlayer
        autoStart={isOpened}
        videoId="HpyfxFYVZwk"
        startSeconds={127}
        endSeconds={155}
        trackTitle="Pujaningsih (02:07–02:35)"
        artistName="Wisnu Jaya"
      />

      {/* Aksen Cahaya Emas Lembut */}
      <div
        aria-hidden="true"
        className="pointer-events-none fixed inset-0 bg-[radial-gradient(circle_at_top,_rgba(197,168,128,0.15),_transparent_60%)]"
      />

      {/* COVER / SAMPUL DEPAN */}
      <AnimatePresence>
        {!isOpened && (
          <motion.section
            key="cover"
            initial={{ opacity: 1 }}
            exit={{ opacity: 0, y: -36 }}
            transition={{ duration: 0.75, ease: "easeInOut" }}
            className="fixed inset-0 z-50 flex items-center justify-center bg-[#231F1C] px-5 text-center"
          >
            <div className="max-w-md w-full rounded-t-full border border-[#C5A880]/50 bg-[#FAF7F2] pt-14 pb-10 px-7 shadow-2xl space-y-5">
              <p className="text-[11px] uppercase tracking-[0.28em] text-[#8C6D46]">
                The Wedding of
              </p>

              <h1 className="font-serif text-4xl sm:text-5xl text-[#2B2623] leading-tight">
                Kevin{" "}
                <span className="italic font-normal text-[#9E7B4F]">&amp;</span>{" "}
                Safina
              </h1>

              <p className="text-xs text-[#6F655A] tracking-wider">
                Sabtu, 15 Mei 2027 • Kembangan, Jakarta Barat
              </p>

              <GununganDivider className="py-1" />

              <div className="space-y-1">
                <p className="text-[11px] uppercase tracking-widest text-[#8A7F72]">
                  Kepada Yth. Bapak/Ibu/Saudara/i
                </p>
                <p className="text-sm font-medium text-[#2B2623]">
                  Tamu Undangan Kehormatan
                </p>
              </div>

              <button
                type="button"
                onClick={() => setIsOpened(true)}
                className="mt-2 inline-flex items-center gap-2 px-7 py-3 rounded-full bg-[#8C6D46] hover:bg-[#735735] text-white text-xs uppercase tracking-[0.18em] transition shadow-md cursor-pointer"
              >
                <MailOpen className="w-4 h-4" />
                Buka Undangan
              </button>
            </div>
          </motion.section>
        )}
      </AnimatePresence>

      {/* KONTEN UTAMA UNDANGAN */}
      <div className="relative z-10 max-w-2xl mx-auto px-5 py-16 sm:py-24 space-y-24">
        {/* 1. HERO SECTION + COUNTDOWN */}
        <motion.section
          initial="hidden"
          animate={isOpened ? "visible" : "hidden"}
          variants={sectionReveal}
          className="text-center space-y-8"
        >
          <div className="space-y-1.5">
            <p className="font-serif italic text-xl text-[#8C6D46]">
              Bismillahirrahmanirrahim
            </p>
            <p className="text-xs uppercase tracking-[0.2em] text-[#6F655A]">
              Assalamu’alaikum Warahmatullahi Wabarakatuh
            </p>
          </div>

          <div className="rounded-t-full border border-[#DECFA8] bg-white/90 px-6 sm:px-12 pt-14 pb-10 shadow-sm space-y-6">
            <p className="text-xs uppercase tracking-[0.25em] text-[#8C6D46]">
              Walimatul ‘Urs
            </p>

            <h1 className="font-serif text-4xl sm:text-5xl text-[#2B2623] leading-snug">
              Kevin Chandra Pangestu
              <span className="block font-serif italic text-2xl text-[#9E7B4F] my-1.5">
                &amp;
              </span>
              Safinatunnajah
            </h1>

            <GununganDivider />

            <blockquote className="text-xs sm:text-sm text-[#5C5349] leading-relaxed max-w-md mx-auto">
              “Dan di antara tanda-tanda (kebesaran)-Nya ialah Dia menciptakan
              pasangan-pasangan untukmu dari jenismu sendiri, agar kamu cenderung
              dan merasa tenteram kepadanya. Dan Dia jadikan di antaramu rasa
              kasih dan sayang.”
              <footer className="mt-2 font-medium text-[#8C6D46] not-italic">
                — QS. Ar-Rum: 21
              </footer>
            </blockquote>
          </div>

          <div className="space-y-4 pt-2">
            <p className="text-xs uppercase tracking-[0.22em] text-[#6F655A]">
              Menghitung Hari Bahagia
            </p>
            <CountdownTimer targetDate="2027-05-15T08:00:00+07:00" />
          </div>
        </motion.section>

        {/* 2. PROFIL MEMPELAI */}
        <motion.section
          initial="hidden"
          whileInView="visible"
          viewport={{ once: true, amount: 0.2 }}
          variants={sectionReveal}
          className="text-center space-y-8"
        >
          <p className="text-sm text-[#5C5349] leading-relaxed max-w-lg mx-auto">
            Dengan memohon rahmat dan ridho Allah Subhanahu Wa Ta’ala, kami
            mengajak Bapak/Ibu/Saudara/i untuk turut menyaksikan dan mendoakan
            ikatan suci kami:
          </p>

          <div className="rounded-3xl border border-[#DECFA8] bg-white p-7 sm:p-10 shadow-xs space-y-7">
            <div className="space-y-1">
              <h2 className="font-serif text-3xl text-[#2B2623]">
                Kevin Chandra Pangestu, S.Kep.
              </h2>
              <p className="text-xs text-[#7A7065]">
                Putra dari Ibu Sri Nuri
              </p>
            </div>

            <GununganDivider />

            <div className="space-y-1">
              <h2 className="font-serif text-3xl text-[#2B2623]">
                Safinatunnajah
              </h2>
              <p className="text-xs text-[#7A7065]">
                Putri dari Bapak Nasum &amp; Ibu
              </p>
            </div>
          </div>
        </motion.section>

        {/* 3. GALERI POLAROID MELAYANG */}
        <motion.section
          initial="hidden"
          whileInView="visible"
          viewport={{ once: true, amount: 0.15 }}
          variants={sectionReveal}
          className="space-y-6"
        >
          <div className="text-center space-y-1.5">
            <p className="text-xs uppercase tracking-[0.22em] text-[#8C6D46]">
              Momen Pilihan
            </p>
            <h2 className="font-serif text-3xl text-[#2B2623]">
              Potret Menuju Hari H
            </h2>
          </div>

          <PolaroidGallery />
        </motion.section>

        {/* 4. DETAIL WAKTU & LOKASI ACARA */}
        <motion.section
          initial="hidden"
          whileInView="visible"
          viewport={{ once: true, amount: 0.2 }}
          variants={sectionReveal}
          className="space-y-6"
        >
          <div className="text-center space-y-1.5">
            <p className="text-xs uppercase tracking-[0.22em] text-[#8C6D46]">
              Susunan Acara
            </p>
            <h2 className="font-serif text-3xl text-[#2B2623]">
              Waktu &amp; Lokasi
            </h2>
          </div>

          <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div className="rounded-3xl border border-[#DECFA8] bg-white p-6 text-center space-y-3 shadow-xs">
              <h3 className="font-serif text-2xl text-[#8C6D46]">Akad Nikah</h3>
              <div className="space-y-1.5 text-sm text-[#4D453D]">
                <p className="flex items-center justify-center gap-2 font-medium">
                  <Calendar className="w-4 h-4 text-[#8C6D46]" />
                  Sabtu, 15 Mei 2027
                </p>
                <p className="flex items-center justify-center gap-2 text-xs text-[#7A7065]">
                  <Clock className="w-3.5 h-3.5 text-[#8C6D46]" />
                  08.00 – 10.00 WIB
                </p>
              </div>
            </div>

            <div className="rounded-3xl border border-[#DECFA8] bg-white p-6 text-center space-y-3 shadow-xs">
              <h3 className="font-serif text-2xl text-[#8C6D46]">Resepsi</h3>
              <div className="space-y-1.5 text-sm text-[#4D453D]">
                <p className="flex items-center justify-center gap-2 font-medium">
                  <Calendar className="w-4 h-4 text-[#8C6D46]" />
                  Sabtu, 15 Mei 2027
                </p>
                <p className="flex items-center justify-center gap-2 text-xs text-[#7A7065]">
                  <Clock className="w-3.5 h-3.5 text-[#8C6D46]" />
                  11.00 – 14.00 WIB
                </p>
              </div>
            </div>
          </div>

          <div className="rounded-3xl border border-[#DECFA8] bg-white p-6 sm:p-8 text-center space-y-4 shadow-xs">
            <div className="w-11 h-11 rounded-full bg-[#F5EFE6] border border-[#E3D8C6] text-[#8C6D46] flex items-center justify-center mx-auto">
              <MapPin className="w-5 h-5" />
            </div>

            <div className="space-y-1">
              <span className="text-[11px] uppercase tracking-[0.2em] text-[#8C6D46]">
                Lokasi Acara
              </span>
              <h3 className="font-serif text-2xl text-[#2B2623]">
                Kediaman Mempelai Wanita
              </h3>
              <p className="text-xs sm:text-sm text-[#5C5349] max-w-md mx-auto">
                Kembangan, Jakarta Barat, DKI Jakarta
              </p>
            </div>

            <div className="pt-1">
              <a
                href="https://maps.google.com/?q=Kembangan,+Jakarta+Barat"
                target="_blank"
                rel="noopener noreferrer"
                className="inline-flex items-center gap-2 px-6 py-2.5 rounded-full bg-[#231F1C] hover:bg-[#38312C] text-[#F5E6CC] text-xs font-medium uppercase tracking-wider transition"
              >
                Buka Google Maps
                <ExternalLink className="w-3.5 h-3.5" />
              </a>
            </div>
          </div>
        </motion.section>

        {/* 5. AMPLOP DIGITAL */}
        <motion.section
          initial="hidden"
          whileInView="visible"
          viewport={{ once: true, amount: 0.2 }}
          variants={sectionReveal}
          className="space-y-6"
        >
          <div className="text-center space-y-1.5">
            <p className="text-xs uppercase tracking-[0.22em] text-[#8C6D46]">
              Tanda Kasih
            </p>
            <h2 className="font-serif text-3xl text-[#2B2623]">
              Amplop Digital
            </h2>
            <p className="text-xs text-[#6F655A] max-w-md mx-auto">
              Doa restu Anda merupakan karunia yang sangat berarti bagi kami.
              Namun jika memberi adalah ungkapan tanda kasih, Anda dapat
              mengirimkannya melalui rekening berikut:
            </p>
          </div>

          <DigitalGift />
        </motion.section>

        {/* 6. RSVP & WISHLIST DENGAN AI + DATABASE */}
        <motion.section
          initial="hidden"
          whileInView="visible"
          viewport={{ once: true, amount: 0.15 }}
          variants={sectionReveal}
          className="space-y-6"
        >
          <div className="text-center space-y-1.5">
            <p className="inline-flex items-center gap-1.5 text-xs uppercase tracking-[0.22em] text-[#8C6D46]">
              <Sparkles className="w-3.5 h-3.5" />
              Konfirmasi &amp; Doa Restu
            </p>
            <h2 className="font-serif text-3xl text-[#2B2623]">
              RSVP &amp; Ucapan Selamat
            </h2>
            <p className="text-xs text-[#6F655A] max-w-md mx-auto">
              Tulis ucapan singkat lalu gunakan tombol{" "}
              <strong className="text-[#8C6D46]">Perindah dengan AI</strong>{" "}
              agar untaian doanya terasa lebih hangat dan puitis.
            </p>
          </div>

          <RsvpWishlist />
        </motion.section>

        {/* FOOTER PENUTUP */}
        <footer className="text-center space-y-3 pt-8 border-t border-[#E3D8C6]">
          <GununganDivider className="mb-4" />
          <p className="text-xs text-[#5C5349] leading-relaxed max-w-md mx-auto">
            Merupakan suatu kehormatan dan kebahagiaan bagi keluarga besar
            kedua mempelai apabila Bapak/Ibu/Saudara/i berkenan hadir dan
            memberikan doa restu.
          </p>
          <p className="font-serif italic text-base text-[#8C6D46]">
            Wassalamu’alaikum Warahmatullahi Wabarakatuh
          </p>
          <p className="font-serif text-2xl text-[#2B2623] pt-1">
            Kevin &amp; Safina
          </p>
        </footer>
      </div>
    </main>
  );
}
