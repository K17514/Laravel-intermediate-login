# Laravel-intermediate-login

1. Migrate
2. make the 2 controllers first
3. masukkan controller ke routes
4. buat app layout: --------------------------------------------------------------------------------------------------------------------

	<!DOCTYPE html>
	<html lang="en">
	<head>
	<meta charset="utf-8" />
	<meta name="viewport" content="width=device-width, initial-scale=1" />
	<title>@yield('title', config('app.name'))</title>
	<script src="https://cdn.tailwindcss.com"></script>
	</head>

	<body class="min-h-screen bg-gradient-to-br from-sky-50 via-white to-rose-50 flex items-center justify-center">
	<div class="w-full max-w-4xl mx-auto p-6">
	<div class="flex flex-col lg:flex-row bg-white/70 backdrop-blur-md rounded-2xl shadow-xl overflow-hidden">
	<div class="hidden lg:flex lg:w-1/2 p-10 bg-gradient-to-b from-indigo-600 to-indigo-400 text-white items-center justify-center">
	<div class="space-y-6 text-center">
	<div class="mx-auto w-28 h-28 rounded-full bg-white/20 flex items-center justify-center text-3xl font-bold">LA</div>
	<h2 class="text-3xl font-extrabold">Welcome back</h2>
	<p class="opacity-90">Sign in to access your dashboard and manage your account.</p>
	</div>
	</div>

	<div class="w-full lg:w-1/2 p-8 md:p-12">
	@yield('content')
	</div>
	</div>

	<p class="text-center mt-6 text-sm text-slate-600">© {{ date('Y') }} {{config('app.name')}}. All rights reserved.</p>
	</div>
	</body>
	</html>

5. Buat alert:-------------------------------------------------------------------------------------------------------------------------------

	@if(session('status'))
	<div class="mb-4 p-3 rounded-md bg-green-50 border border-green-100 text-green-800">
	{{ session('status') }}
	</div>
	@endif
	
	
	@if($errors->any())
	<div class="mb-4 p-3 rounded-md bg-rose-50 border border-rose-100 text-rose-800">
	<ul class="list-disc pl-5">
	@foreach($errors->all() as $error)
	<li>{{ $error }}</li>
	@endforeach
	</ul>
	</div>
	@endif

6. Buat login:---------------------------[field copy paste saja]--------------------------------------------------------------

	@extends('app')
	@section('title','Register')
	

	@section('content')
	<div class="max-w-md mx-auto">
	<div class="mb-6 text-center">
	<a href="{{ url('/') }}" class="inline-flex items-center gap-2 text-indigo-600 font-semibold">
	<span class="text-2xl">{{ config('app.name') }}</span>
	</a>
	<p class="text-slate-500 mt-2">Sign in to your account</p>
	</div>


	@include('alert')


	<form method="POST" action="{{ route('login') }}" class="space-y-4">
	@csrf


	<div>
	<label for="email" class="block text-sm font-medium text-slate-700">Email</label>
	<input id="email" name="email" type="email" value="{{ old('email') }}" required autofocus
	class="mt-1 block w-full rounded-lg border border-slate-200 px-4 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-300" />
	@error('email') <p class="mt-1 text-xs text-rose-600">{{ $message }}</p> @enderror
	</div>


	<div>
	<label for="password" class="block text-sm font-medium text-slate-700">Password</label>
	<input id="password" name="password" type="password" required
	class="mt-1 block w-full rounded-lg border border-slate-200 px-4 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-300" />
	@error('password') <p class="mt-1 text-xs text-rose-600">{{ $message }}</p> @enderror
	</div>


	<div>
	<button type="submit" class="w-full inline-flex items-center justify-center gap-2 rounded-lg px-4 py-2 bg-indigo-600 text-white font-semibold hover:bg-indigo-700 	focus:outline-none focus:ring-2 focus:ring-indigo-300">
	Sign in
	</button>
	</div>


	<div class="text-center text-sm text-slate-600">
	Don't have an account? <a href="{{ route('register') }}" class="text-indigo-600 font-medium hover:underline">Create one</a>
	</div>
	</form>
	</div>
	@endsection

7. Masukkan View ke LoginController:--------------------------------------------------------------------------------------------------

	public function showLoginForm()
    {
        return view('login');
    }

8. Tampilkan Login sebagai halaman utamanya + route -----------------------------------------------------------------------------------

	Route::get('/login', [LoginController::class, 'showLoginForm'])->name('login');


9. buat register:----------------------------------------------------------------------------------------------------------------------

	@extends('app')
	
	@section('title','Register')

	@section('content')
	<div class="max-w-md mx-auto">
	<div class="mb-6 text-center">
	<a href="{{ url('/') }}" class="inline-flex items-center gap-2 text-indigo-600 font-semibold">
	<span class="text-2xl">{{ config('app.name') }}</span>
	</a>
	<p class="text-slate-500 mt-2">Create a new account</p>
	</div>

	@include('alert')

	<form method="POST" action="{{ route('register') }}" class="space-y-4">
	@csrf
	
	<div>
	<label for="name" class="block text-sm font-medium text-slate-700">Full name</label>
	<input id="name" name="name" type="text" value="{{ old('name') }}" required autofocus
	class="mt-1 block w-full rounded-lg border border-slate-200 px-4 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-300" />
	@error('name') <p class="mt-1 text-xs text-rose-600">{{ $message }}</p> @enderror
	</div>

	<div>
	<label for="email" class="block text-sm font-medium text-slate-700">Email</label>
	<input id="email" name="email" type="email" value="{{ old('email') }}" required
	class="mt-1 block w-full rounded-lg border border-slate-200 px-4 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-300" />
	@error('email') <p class="mt-1 text-xs text-rose-600">{{ $message }}</p> @enderror
	</div>

	<div class="grid grid-cols-1 md:grid-cols-2 gap-4">
	<div>
	<label for="password" class="block text-sm font-medium text-slate-700">Password</label>
	<input id="password" name="password" type="password" required
	class="mt-1 block w-full rounded-lg border border-slate-200 px-4 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-300" />
	@error('password') <p class="mt-1 text-xs text-rose-600">{{ $message }}</p> @enderror
	</div>

	<div>
	<label for="password_confirmation" class="block text-sm font-medium text-slate-700">Confirm password</label>
	<input id="password_confirmation" name="password_confirmation" type="password" required
	class="mt-1 block w-full rounded-lg border border-slate-200 px-4 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-300" />
	</div>
	</div>

	<div>
	<button type="submit" class="w-full inline-flex items-center justify-center gap-2 rounded-lg px-4 py-2 bg-emerald-600 text-white font-semibold hover:bg-emerald-700 	focus:outline-none focus:ring-2 focus:ring-emerald-300">
	Create account
	</button>
	</div>

	<div class="text-center text-sm text-slate-600">
	Already have an account? <a href="{{ route('login') }}" class="text-indigo-600 font-medium hover:underline">Sign in</a>
	</div>
	</form>
	</div>
	@endsection

10. Masukkan View ke RegisterController:-------------------------------------------------------------------------------------------------

	public function showRegistrationForm()
    {
        return view('register');
    }

11. Masukkan ke route: -----------------------------------------------------------------------------------------------------------------
	
	Route::get('/register', [RegisterController::class, 'showRegistrationForm'])->name('register');

12. Setelah sudah bisa diakses login dan register, masukkin register post actionnya ----------------------------------------------------

    public function register(Request $request)
    {
        $validated = $request->validate([
            'name'                  => ['required', 'string', 'max:255'],
            'email'                 => ['required', 'string', 'email', 'max:255', 'unique:users'],
            'password'              => ['required', 'string', 'min:8', 'confirmed'],
        ]);

        $user = User::create([
            'name'     => $validated['name'],
            'email'    => $validated['email'],
            'password' => Hash::make($validated['password']),
        ]);

        Auth::login($user);

        return redirect('/welcome');
    }

13. Masukkan ke routes post register:-----------------------------------------------------------------------------------------------------

	Route::post('/register', [RegisterController::class, 'register']);


14. Register berhasil, Kembali ke halaman login, buat logika login ----------------------------------------------------------------------

	 public function login(Request $request)
    {
        $credentials = $request->validate([
            'email'    => ['required', 'email'],
            'password' => ['required'],
        ]);

        $remember = $request->boolean('remember');

        if (Auth::attempt($credentials, $remember)) {
            $request->session()->regenerate();

            return redirect()->intended('/welcome'); // change as needed
        }

        return back()->withErrors([
            'email' => 'The provided credentials do not match our records.',
        ])->onlyInput('email');
    }

15. Masukkan ke routes post login:-----------------------------------------------------------------------------------------------------

	Route::post('/login', [LoginController::class, 'login']);


16. Login berhasil, buat tombol log out ---------------------[class sama kayak button dashboard]------------------------------------------------
	
	<nav class="flex items-center justify-end gap-4">
        @auth
            <a
                href="{{ url('/dashboard') }}"
                class="inline-block px-5 py-1.5 dark:text-[#EDEDEC] border-[#19140035] hover:border-[#1915014a] border text-[#1b1b18] dark:border-[#3E3E3A] dark:hover:border-		[#62605b] rounded-sm text-sm leading-normal"
            >
                Dashboard
            </a>


            @if (Route::has('logout'))
                <form method="POST" action="{{ route('logout') }}">
                    @csrf
                    <button
                        type="submit"
                class="inline-block px-5 py-1.5 dark:text-[#EDEDEC] border-[#19140035] hover:border-[#1915014a] border text-[#1b1b18] dark:border-[#3E3E3A] dark:hover:border-		[#62605b] rounded-sm text-sm leading-normal"
                    >
                        Logout
                    </button>
                </form>
            @endif


        @else
            <a
                href="{{ route('login') }}"
                class="inline-block px-5 py-1.5 dark:text-[#EDEDEC] text-[#1b1b18] border border-transparent hover:border-[#19140035] dark:hover:border-[#3E3E3A] rounded-sm 		text-sm leading-normal"
            >
                Log in
            </a>

            @if (Route::has('register'))
                <a
                    href="{{ route('register') }}"
                    class="inline-block px-5 py-1.5 dark:text-[#EDEDEC] border-[#19140035] hover:border-[#1915014a] border text-[#1b1b18] dark:border-[#3E3E3A] 			dark:hover:border-[#62605b] rounded-sm text-sm leading-normal">
                    Register
                </a>
            @endif
        @endauth
    	</nav>

17. Buat logika log out:-------------------------------------------------------------------------------------------------------------------

	public function logout(Request $request)
    {
        Auth::logout();

        $request->session()->invalidate();
        $request->session()->regenerateToken();

        return redirect()->route('login');
    }

18. Masukkan ke routes post login:-----------------------------------------------------------------------------------------------------

	Route::post('/logout', [LoginController::class, 'logout'])->name('logout'); 




DONE
