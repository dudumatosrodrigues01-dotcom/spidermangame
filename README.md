· typescript
import { useState } from "react";
import { Button } from "@/components/ui/button";

// Lista de trajes (use URLs reais depois ou imagens locais)
const suits = [
  {
    name: "Tobey Maguire (2002)",
    img: "https://via.placeholder.com/300x400?text=Tobey+Suit",
  },
  {
    name: "Andrew Garfield (2012)",
    img: "https://via.placeholder.com/300x400?text=Andrew+Suit",
  },
  {
    name: "Tom Holland (MCU)",
    img: "https://via.placeholder.com/300x400?text=Holland+Suit",
  },
  {
    name: "Marvel's Spider‑Man (PS4)",
    img: "https://via.placeholder.com/300x400?text=PS4+Suit",
  },
  {
    name: "LEGO Marvel Super Heroes 2",
    img: "https://via.placeholder.com/300x400?text=LEGO+Suit",
  },
];

export default function SpiderManGame() {
  const [index, setIndex] = useState(0);

  const nextSuit = () => {
    setIndex((prev) => (prev + 1) % suits.length);
  };

  const prevSuit = () => {
    setIndex((prev) => (prev - 1 + suits.length) % suits.length);
  };

  return (
    <div className="w-full h-screen flex flex-col items-center justify-center overflow-hidden bg-gradient-to-br from-purple-700 via-pink-600 to-yellow-400 text-white p-4">
      <h1 className="text-4xl font-bold mb-6 drop-shadow-xl text-center">Jogo de Trajes do Homem-Aranha</h1>

      <div className="flex items-center gap-6">
        <Button className="rounded-2xl px-4 py-2" onClick={prevSuit}>◀</Button>

        <motion.div
          key={index}
          initial={{ opacity: 0, x: 100 }}
          animate={{ opacity: 1, x: 0 }}
          exit={{ opacity: 0, x: -100 }}
          transition={{ duration: 0.4 }}
          className="flex flex-col items-center"
        >
          <img
            src={suits[index].img}
            alt={suits[index].name}
            className="w-60 h-80 object-cover rounded-2xl shadow-2xl border border-white/20"
          />
          <h2 className="text-xl font-semibold mt-4 drop-shadow-md text-center">
            {suits[index].name}
          </h2>
        </motion.div>

        <Button className="rounded-2xl px-4 py-2" onClick={nextSuit}>▶</Button>
      </div>
    </div>
  );
}

