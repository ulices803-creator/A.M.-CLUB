import React from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Coffee, Leaf, Instagram, Facebook } from "lucide-react";
import { motion } from "framer-motion";

export default function AMClubWebsite() {
  return (
    <div className="min-h-screen bg-[#6B8E5E] text-white font-serif">
      {/* Header */}
      <header className="flex flex-col items-center justify-center py-10 px-4 text-center">
        <img
          src="/mnt/data/ChatGPT Image 17 feb 2026, 08_14_04.png"
          alt="A.M. Club Logo"
          className="w-72 md:w-96 h-auto mb-8 drop-shadow-2xl"
        />
        <h1 className="text-5xl font-bold tracking-wide">A.M. CLUB</h1>
        <p className="mt-4 text-lg max-w-2xl">
          Un espacio donde el aroma del café se fusiona con la energía del yoga.
          Bienestar, comunidad y sabor en un mismo lugar.
        </p>
        <div className="mt-6 flex gap-4">
          <Button className="bg-white text-[#6B8E5E] hover:bg-gray-200 rounded-2xl px-6 py-3">
            Reservar Clase
          </Button>
          <Button className="bg-transparent border border-white hover:bg-white hover:text-[#6B8E5E] rounded-2xl px-6 py-3">
            Ver Menú
          </Button>
        </div>
      </header>

      {/* Services Section */}
      <section className="grid md:grid-cols-2 gap-8 px-8 py-16 max-w-6xl mx-auto">
        <motion.div
          initial={{ opacity: 0, y: 40 }}
          whileInView={{ opacity: 1, y: 0 }}
          transition={{ duration: 0.6 }}
        >
          <Card className="bg-white text-[#6B8E5E] rounded-2xl shadow-xl">
            <CardContent className="p-8">
              <Coffee size={40} className="mb-4" />
              <h2 className="text-3xl font-bold mb-4">Cafetería</h2>
              <p>
                Disfruta de café de especialidad, bebidas artesanales y opciones
                saludables en un ambiente tranquilo y natural.
              </p>
            </CardContent>
          </Card>
        </motion.div>

        <motion.div
          initial={{ opacity: 0, y: 40 }}
          whileInView={{ opacity: 1, y: 0 }}
          transition={{ duration: 0.6 }}
        >
          <Card className="bg-white text-[#6B8E5E] rounded-2xl shadow-xl">
            <CardContent className="p-8">
              <Leaf size={40} className="mb-4" />
              <h2 className="text-3xl font-bold mb-4">Club de Yoga</h2>
              <p>
                Clases para todos los niveles enfocadas en equilibrio, fuerza y
                conexión interior. Un espacio diseñado para tu bienestar.
              </p>
            </CardContent>
          </Card>
        </motion.div>
      </section>

      {/* About Section */}
      <section className="bg-white text-[#6B8E5E] py-16 px-8 text-center">
        <h2 className="text-4xl font-bold mb-6">Nuestro Concepto</h2>
        <p className="max-w-3xl mx-auto text-lg">
          A.M. Club nace como un punto de encuentro entre la energía matutina,
          el cuidado personal y la convivencia consciente. Creamos una
          experiencia integral donde puedes iniciar tu día con una práctica de
          yoga y complementarla con una taza de café premium.
        </p>
      </section>

                  {/* Mission Vision Section */}
      <section className="py-20 px-8 max-w-6xl mx-auto grid md:grid-cols-2 gap-10">
        <motion.div initial={{ opacity: 0, y: 40 }} whileInView={{ opacity: 1, y: 0 }} transition={{ duration: 0.6 }}>
          <Card className="bg-white text-[#6B8E5E] rounded-2xl shadow-xl">
            <CardContent className="p-8">
              <h2 className="text-2xl font-bold mb-4">Misión</h2>
              <p className="text-base leading-relaxed">
                Grupo AM Club inspira a nuestra sociedad para buscar tu bienestar mediante una mañana productiva en nuestros centros de servicio. Nos comprometemos con iniciar tus días mediante ejercicio físico, terapias y no menos importante, café de alta pureza, para que cada visita sea un complemento entre entrenamiento, nutrición de cuerpo, mente y alma.
              </p>
            </CardContent>
          </Card>
