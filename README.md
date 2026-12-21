
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#102b46">
<title>کیان سرویس | خدمات نصب و تعمیرات</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Tahoma,Arial;background:#f1f5f9;color:#183047}
header{background:#102b46;color:white;text-align:center;padding:25px}
header h1{margin:0}
main{max-width:650px;margin:25px auto;padding:15px}
.card{background:white;border-radius:15px;padding:22px;margin-bottom:18px;box-shadow:0 3px 15px #0001}
h3{color:#14547a}
label{display:block;margin:14px 0 7px}
input,select,textarea{width:100%;padding:13px;border:1px solid #ccd7e2;border-radius:8px;font:inherit}
textarea{min-height:75px}
button{width:100%;padding:14px;margin-top:13px;border:0;border-radius:9px;background:#087eae;color:white;font:inherit}
button.secondary{background:#526579}
.hidden{display:none}
.message{line-height:2;white-space:pre-wrap}
footer{text-align:center;background:#102b46;color:white;padding:22px}
</style>
</head>
<body>

<header>
<h1>کیان سرویس</h1>
<p>مرکز خدمات نصب و تعمیرات</p>
</header>

<main>
<section class="card" id="authCard">
<h3>ورود یا ثبت‌نام مشتری</h3>

<label>ایمیل</label>
<input id="email" type="email" placeholder="ایمیل شما">

<label>رمز عبور</label>
<input id="password" type="password" placeholder="حداقل ۶ کاراکتر">

<div id="signupFields">
<label>نام و نام خانوادگی</label>
<input id="fullName" placeholder="نام شما">

<label>شماره موبایل</label>
<input id="phone" type="tel" placeholder="شماره موبایل">
</div>

<button id="signupBtn">ثبت‌نام</button>
<button id="loginBtn" class="secondary">ورود به حساب</button>
<p id="authMessage" class="message"></p>
</section>

<section class="card hidden" id="orderCard">
<h3>ثبت درخواست خدمات</h3>
<p id="welcome"></p>

<form id="orderForm">
<label>نوع خدمات</label>
<select id="serviceType" required>
<option value="">انتخاب کنید</option>
<option value="repair">تعمیرات</option>
<option value="installation">نصب</option>
</select>

<label>دستگاه مورد نظر</label>
<select id="appliance" required>
<option value="">انتخاب دستگاه</option>
<option>گاز رومیزی</option>
<option>گاز فردار</option>
<option>هود</option>
<option>لباسشویی</option>
<option>ظرفشویی</option>
<option>یخچال</option>
<option>فریزر</option>
<option>ساید بای ساید</option>
<option>کولر آبی</option>
<option>آنتن هوایی</option>
<option>آنتن ماهواره</option>
</select>

<label>آدرس</label>
<textarea id="address" required placeholder="آدرس کامل"></textarea>

<label>شرح مشکل یا درخواست</label>
<textarea id="description" placeholder="توضیحات بیشتر"></textarea>

<button type="submit">ثبت سفارش</button>
</form>

<p id="orderMessage" class="message"></p>
<button id="logoutBtn" class="secondary">خروج از حساب</button>
</section>
</main>

<footer>
کیان سرویس | تماس: 09232795147
</footer>

<script>
const SUPABASE_URL = 'https://inuinxjrmxraixldseuk.supabase.co';
const SUPABASE_KEY = 'sb_publishable_u9GWxPv3vnW3UASYxSIKcg_wU4';

const db = window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY);
const $ = id => document.getElementById(id);

function showMessage(id, message) {
  $(id).textContent = message;
}

async function refreshPage() {
  const {data:{session},error} = await db.auth.getSession();

  if(error) {
    showMessage('authMessage','خطا در بررسی حساب: '+error.message);
    return;
  }

  if(session) {
    $('authCard').classList.add('hidden');
    $('orderCard').classList.remove('hidden');
    $('welcome').textContent = 'وارد حساب شده‌اید: ' + session.user.email;
  } else {
    $('authCard').classList.remove('hidden');
    $('orderCard').classList.add('hidden');
  }
}

$('signupBtn').addEventListener('click', async () => {
  const email = $('email').value.trim();
  const password = $('password').value;
  const fullName = $('fullName').value.trim();
  const phone = $('phone').value.trim();

  if(!email || password.length < 6 || !fullName || !phone) {
    showMessage('authMessage','لطفاً همه اطلاعات را کامل کنید. رمز باید حداقل ۶ کاراکتر باشد.');
    return;
  }

  showMessage('authMessage','در حال ثبت‌نام...');

  const {data,error} = await db.auth.signUp({
    email,
    password,
    options:{data:{full_name:fullName,phone:phone}}
  });

  if(error) {
    showMessage('authMessage','خطا: '+error.message);
    return;
  }

  if(data.session) {
    showMessage('authMessage','ثبت‌نام موفق بود.');
    await refreshPage();
  } else {
    showMessage('authMessage','ثبت‌نام انجام شد. ایمیل خود را برای تأیید حساب بررسی کنید؛ سپس وارد شوید.');
  }
});

$('loginBtn').addEventListener('click', async () => {
  const email = $('email').value.trim();
  const password = $('password').value;

  if(!email || !password) {
    showMessage('authMessage','ایمیل و رمز عبور را وارد کنید.');
    return;
  }

  showMessage('authMessage','در حال ورود...');

  const {error} = await db.auth.signInWithPassword({email,password});

  if(error) {
    showMessage('authMessage','خطا: '+error.message);
    return;
  }

  showMessage('authMessage','ورود موفق بود.');
  await refreshPage();
});

$('orderForm').addEventListener('submit', async event => {
  event.preventDefault();

  const {data:{user},error:userError} = await db.auth.getUser();

  if(userError || !user) {
    showMessage('orderMessage','ابتدا وارد حساب شوید.');
    return;
  }

  const order = {
    customer_id:user.id,
    customer_name:user.user_metadata.full_name || user.email,
    customer_phone:user.user_metadata.phone || '',
    address:$('address').value.trim(),
    appliance:$('appliance').value,
    service_type:$('serviceType').value,
    problem_description:$('description').value.trim()
  };

  showMessage('orderMessage','در حال ثبت سفارش...');

  const {error} = await db.from('orders').insert(order);

  if(error) {
    showMessage('orderMessage','ثبت سفارش انجام نشد: '+error.message);
    return;
  }

  showMessage('orderMessage','سفارش شما با موفقیت ثبت شد.');
  $('orderForm').reset();
});

$('logoutBtn').addEventListener('click', async () => {
  await db.auth.signOut();
  await refreshPage();
});

db.auth.onAuthStateChange(() => {
  refreshPage();
});

refreshPage();
</script>
</body>
</html>
