import { Card, CardContent } from "@/components/ui/card"; import { Button } from "@/components/ui/button"; import { Input } from "@/components/ui/input"; import { Textarea } from "@/components/ui/textarea"; import { motion } from "framer-motion"; import { Phone, Mail, MapPin, Facebook, Instagram, Twitter, MessageCircle } from "lucide-react";

export default function UrbanPestSolutions() { return ( <div className="min-h-screen bg-green-50 text-gray-800">

<header className="bg-green-700 text-white p-4 flex justify-between items-center">
    <h1 className="text-xl font-bold">Urban Pest Solutions</h1>
    <nav className="space-x-6 hidden md:block">
      <a href="#services" className="hover:underline">Services</a>
      <a href="#contact" className="hover:underline">Contact</a>
    </nav>
  </header>

  <section className="p-12 text-center bg-green-100">
    <motion.h1
      initial={{ opacity: 0, y: -20 }}
      animate={{ opacity: 1, y: 0 }}
      className="text-4xl font-bold mb-4"
    >
      Professional Pest Control in Surat
    </motion.h1>

    <p className="text-lg mb-6">
      Safe and effective pest control services for homes and businesses.
    </p>

    <div className="flex justify-center gap-4 flex-wrap">
      <a href="tel:9822030417">
        <Button className="bg-green-700 hover:bg-green-800">Call Now</Button>
      </a>

      <a href="https://wa.me/919822030417" target="_blank">
        <Button className="bg-green-600 hover:bg-green-700 flex gap-2">
          <MessageCircle size={18}/> WhatsApp
        </Button>
      </a>
    </div>
  </section>

  <section id="services" className="p-10 grid md:grid-cols-3 gap-6">
    {["Termite Control","Cockroach Control","Rodent Control","Bed Bug Treatment","Mosquito Control","Ant Control"].map((service, i) => (
      <Card key={i} className="rounded-2xl shadow">
        <CardContent className="p-6 text-center">
          <h3 className="text-xl font-semibold">{service}</h3>
          <p className="text-sm mt-2">Professional treatment to keep your property pest‑free.</p>
        </CardContent>
      </Card>
    ))}
  </section>

  <section id="contact" className="p-10 bg-white">
    <h2 className="text-3xl font-bold text-center mb-8">Contact Urban Pest Solutions</h2>

    <div className="max-w-xl mx-auto space-y-4">
      <div className="flex items-center gap-3">
        <Phone size={18}/>
        <p>9822030417</p>
      </div>

      <div className="flex items-center gap-3">
        <Mail size={18}/>
        <p>vedantbahekar0@gmail.com</p>
      </div>

      <div className="flex items-center gap-3">
        <MapPin size={18}/>
        <p>Dindoli, Surat, Gujarat - 394210</p>
      </div>
    </div>

    <form className="max-w-xl mx-auto mt-8 space-y-4">
      <Input placeholder="Your Name" />
      <Input placeholder="Phone Number" />
      <Textarea placeholder="Describe your pest problem" />
      <Button className="w-full bg-green-700 hover:bg-green-800">Send Request</Button>
    </form>

    <div className="flex justify-center gap-6 mt-10">
      <Facebook />
      <Instagram />
      <Twitter />
      <MessageCircle />
    </div>
  </section>

  <footer className="bg-green-700 text-white text-center p-4">
    © {new Date().getFullYear()} Urban Pest Solutions
  </footer>

</div>

); }
