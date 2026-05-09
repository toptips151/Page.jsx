# top tips 151
export default function TopTips151PremiumWebsite() { return ( <div className="min-h-screen bg-black text-white font-sans overflow-hidden"> <nav className="flex items-center justify-between px-6 md:px-16 py-5 border-b border-gray-800 bg-black sticky top-0 z-50"> <div className="text-3xl font-bold text-yellow-400"> TOP TIPS <span className="text-white">151</span> </div>

<ul className="hidden md:flex gap-8 text-gray-300 font-medium">
      <li className="hover:text-yellow-400 cursor-pointer">Home</li>
      <li className="hover:text-yellow-400 cursor-pointer">Services</li>
      <li className="hover:text-yellow-400 cursor-pointer">Portfolio</li>
      <li className="hover:text-yellow-400 cursor-pointer">Reviews</li>
      <li className="hover:text-yellow-400 cursor-pointer">Contact</li>
    </ul>

    <button className="bg-yellow-400 text-black px-5 py-3 rounded-2xl font-bold hover:scale-105 transition">
      Get Started
    </button>
  </nav>

  <section className="grid md:grid-cols-2 items-center px-6 md:px-16 py-20 gap-10 bg-gradient-to-b from-black to-gray-950">
    <div>
      <div className="inline-block border border-yellow-400 text-yellow-400 px-4 py-2 rounded-full text-sm mb-6">
        WELCOME TO TOP TIPS 151
      </div>

      <h1 className="text-5xl md:text-7xl font-extrabold leading-tight mb-6">
        Edit <span className="text-yellow-400">Smarter.</span>
        <br />
        Create <span className="text-yellow-400">Better.</span>
      </h1>

      <p className="text-gray-400 text-lg leading-8 max-w-xl mb-8">
        Professional video editing, YouTube growth and Instagram tips
        to help creators grow faster online.
      </p>

      <div className="flex flex-wrap gap-4">
        <button className="bg-yellow-400 text-black px-8 py-4 rounded-2xl font-bold hover:scale-105 transition">
          Our Services
        </button>

        <button className="border border-yellow-400 text-yellow-400 px-8 py-4 rounded-2xl font-bold hover:bg-yellow-400 hover:text-black transition">
          Contact Us
        </button>
      </div>
    </div>

    <div className="relative flex justify-center">
      <div className="absolute w-96 h-96 bg-yellow-400 rounded-full blur-3xl opacity-20"></div>

      <img
        src="https://images.unsplash.com/photo-1574717024653-61fd2cf4d44d?q=80&w=1200&auto=format&fit=crop"
        alt="editor"
        className="relative rounded-[40px] shadow-2xl border border-gray-800 max-h-[550px] object-cover"
      />
    </div>
  </section>

  <section className="py-20 px-6 md:px-16 bg-black">
    <div className="text-center mb-14">
      <h2 className="text-5xl font-bold text-yellow-400 mb-4">
        Our Services
      </h2>
      <p className="text-gray-400 text-lg">
        Everything you need to grow online.
      </p>
    </div>

    <div className="grid md:grid-cols-4 gap-8">
      {[
        'Video Editing',
        'Reels Editing',
        'YouTube Editing',
        'Social Media Tips',
      ].map((service, index) => (
        <div
          key={index}
          className="bg-gray-950 border border-gray-800 rounded-3xl p-8 hover:border-yellow-400 hover:-translate-y-2 transition duration-300"
        >
          <div className="w-16 h-16 bg-yellow-400 rounded-2xl mb-6"></div>

          <h3 className="text-2xl font-bold mb-4 text-white">
            {service}
          </h3>

          <p className="text-gray-400 leading-7">
            High-quality service for creators and businesses.
          </p>
        </div>
      ))}
    </div>
  </section>

  <section className="py-20 px-6 md:px-16 bg-gradient-to-r from-yellow-400 to-yellow-300 text-black">
    <div className="grid md:grid-cols-4 gap-10 text-center">
      <div>
        <h3 className="text-5xl font-extrabold">500+</h3>
        <p className="mt-3 text-lg font-semibold">Happy Clients</p>
      </div>

      <div>
        <h3 className="text-5xl font-extrabold">800+</h3>
        <p className="mt-3 text-lg font-semibold">Projects Done</p>
      </div>

      <div>
        <h3 className="text-5xl font-extrabold">2+</h3>
        <p className="mt-3 text-lg font-semibold">Years Experience</p>
      </div>

      <div>
        <h3 className="text-5xl font-extrabold">4.9★</h3>
        <p className="mt-3 text-lg font-semibold">Client Rating</p>
      </div>
    </div>
  </section>

  <section className="py-20 px-6 md:px-16 bg-black">
    <div className="text-center mb-14">
      <h2 className="text-5xl font-bold text-yellow-400 mb-4">
        Recent Projects
      </h2>
    </div>

    <div className="grid md:grid-cols-4 gap-6">
      {[
        'Cinematic Edit',
        'Instagram Reels',
        'YouTube Edit',
        'Gaming Edit',
      ].map((item, index) => (
        <div
          key={index}
          className="overflow-hidden rounded-3xl border border-gray-800 group"
        >
          <img
            src="https://images.unsplash.com/photo-1492691527719-9d1e07e534b4?q=80&w=1200&auto=format&fit=crop"
            alt="project"
            className="h-60 w-full object-cover group-hover:scale-110 transition duration-500"
          />

          <div className="p-5 bg-gray-950">
            <h3 className="text-xl font-bold text-white">{item}</h3>
          </div>
        </div>
      ))}
    </div>
  </section>

  <section className="py-20 px-6 md:px-16 bg-gray-950">
    <div className="text-center mb-14">
      <h2 className="text-5xl font-bold text-yellow-400 mb-4">
        Client Reviews
      </h2>
    </div>

    <div className="grid md:grid-cols-3 gap-8">
      {['Amazing work!', 'Best editing service!', 'Highly recommended!'].map(
        (review, index) => (
          <div
            key={index}
            className="bg-black border border-gray-800 rounded-3xl p-8"
          >
            <div className="text-yellow-400 text-2xl mb-4">★★★★★</div>
            <p className="text-gray-300 leading-8 text-lg">{review}</p>
          </div>
        )
      )}
    </div>
  </section>

  <section className="py-20 px-6 md:px-16 text-center bg-black">
    <h2 className="text-5xl font-bold text-yellow-400 mb-6">
      Let's Work Together
    </h2>

    <p className="text-gray-400 text-lg mb-8">
      Contact for video editing and social media growth.
    </p>

    <button className="bg-yellow-400 text-black px-10 py-5 rounded-2xl text-lg font-bold hover:scale-105 transition">
      Contact Now
    </button>
  </section>

  <footer className="border-t border-gray-800 py-8 text-center text-gray-500 bg-black">
    © 2026 Top Tips 151 • All Rights Reserved
  </footer>
</div>

) }
