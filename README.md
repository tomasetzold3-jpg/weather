export default function WeatherBusinessPage() {
  return (
    <div className="min-h-screen bg-gradient-to-b from-blue-900 via-blue-700 to-sky-500 text-white">
      <section className="max-w-6xl mx-auto px-6 py-20 text-center">
        <div className="flex justify-center mb-6">
          <div className="w-24 h-24 rounded-full bg-gradient-to-br from-yellow-300 via-cyan-300 to-blue-600 flex items-center justify-center shadow-2xl border-4 border-white/30">
            <span className="text-5xl">🌩️</span>
          </div>
        </div>


        <div className="inline-block mb-4 px-4 py-2 rounded-full bg-white/10 backdrop-blur">
          <span className="font-semibold tracking-wider">ETZOLD'S WEATHER</span>
        </div>


        <h1 className="text-5xl md:text-6xl font-bold mb-4">
          Local Weather Updates You Can Trust
        </h1>


        <p className="text-xl mb-8 max-w-2xl mx-auto">
          Daily forecasts, storm alerts, radar tracking, and local weather insights for your community.
        </p>


        <button className="bg-yellow-400 text-blue-900 px-6 py-3 rounded-2xl font-semibold shadow-lg hover:scale-105 transition-transform">
          Get Weather Alerts
        </button>
      </section>

      <section className="max-w-6xl mx-auto px-6 py-12 grid md:grid-cols-3 gap-6">
        <div className="bg-white/10 p-6 rounded-3xl backdrop-blur">
          <h2 className="text-2xl font-bold mb-3">Daily Forecasts</h2>
          <p>Accurate local forecasts updated every day.</p>
        </div>
        <div className="bg-white/10 p-6 rounded-3xl backdrop-blur">
          <h2 className="text-2xl font-bold mb-3">Storm Alerts</h2>
          <p>Stay prepared with severe weather notifications.</p>
        </div>


        <div className="bg-white/10 p-6 rounded-3xl backdrop-blur">
          <h2 className="text-2xl font-bold mb-3">Business Reports</h2>
          <p>Weather intelligence for construction, events, and agriculture.</p>
        </div>
      </section>

      <section className="max-w-6xl mx-auto px-6 py-12">
        <h2 className="text-4xl font-bold text-center mb-8">Live Radar Map</h2>
        <div className="bg-white rounded-3xl overflow-hidden shadow-2xl">
          <iframe
            title="Weather Radar"
            src="https://embed.windy.com/embed2.html"
            className="w-full h-[500px]"
          />
        </div>
      </section>

      <section className="max-w-3xl mx-auto px-6 py-16">
        <div className="bg-white/10 backdrop-blur rounded-3xl p-8 shadow-xl">
          <h2 className="text-4xl font-bold text-center mb-4">
            Subscribe for Weather Alerts
          </h2>
          <p className="text-center mb-8">
            Get forecast updates and severe weather alerts by email or SMS.
          </p>

          <form className="space-y-4">
            <input type="text" placeholder="Your Name" className="w-full p-3 rounded-xl text-black" />
            <input type="email" placeholder="Email Address" className="w-full p-3 rounded-xl text-black" />
            <input type="tel" placeholder="Mobile Number for SMS Alerts" className="w-full p-3 rounded-xl text-black" />
            <select className="w-full p-3 rounded-xl text-black">
              <option>Email Forecasts</option>
              <option>Email Severe Weather Alerts</option>
              <option>SMS Severe Weather Alerts</option>
              <option>Email + SMS Alerts</option>
            </select>

            <label className="flex items-center gap-2 text-sm">
              <input type="checkbox" />
              I agree to receive weather alert text messages.
            </label>
            <button              type="submit"              className="w-full bg-yellow-400 text-blue-900 font-bold py-3 rounded-2xl"            >              Subscribe Now            </button>
          </form>
        </div>
      </section>

      <section className="max-w-4xl mx-auto px-6 py-16 text-center">
        <h2 className="text-4xl font-bold mb-4">Contact Us</h2>
        <p>Email: tomasetzold3@gmail.com</p>
        <p>Phone: (555) 123-4567</p>
      </section>
    </div>
  );
}
