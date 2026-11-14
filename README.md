# 🐾 WhiskerDoc — Frontend

Frontend application for **WhiskerDoc**, a pet healthcare platform connecting pet owners with licensed veterinarians for online and in-person appointments.

🔗 **Backend:** [whisker_doc_backend](https://github.com/mehedi-imam241/whisker_doc_backend)

**Tech Stack:** Next.js 13 · React 18 · Apollo Client (GraphQL) · Redux Toolkit · Tailwind CSS · Material Tailwind · MUI · Leaflet Maps · Stripe.js · Cloudinary · TinyMCE · Socket.io

---

## ✨ Features

### 🏠 Landing Page
Hero sections showcasing offline visits and online consultations, info cards for pet owners and veterinarians.

![Landing Page](screenshots/landing.png)

---

### 🔐 Authentication
Role-based login and registration — sign up as a **Pet Owner** or a **Veterinarian**.

| Login | Register |
|:---:|:---:|
| ![Login](screenshots/login.png) | ![Register](screenshots/register.png) |

---

### 🐶 Pet Dashboard
Manage your pets, view upcoming and past appointments at a glance. Each appointment card shows time slot, date, vet name, and type (Online/In-Person).

![User Dashboard](screenshots/user_dashboard.png)

---

### 🗺️ Find a Vet
Browse registered veterinarians with their profile details, ratings and appointment counts. Sort by ratings to find the best match.

![Find Vets](screenshots/find_vets.png)

---

### 📋 Vet Profile & Map
View detailed vet information including degree, registration number, and clinic location on an interactive **Leaflet map**. Book appointments directly from the profile.

![Vet Profile](screenshots/book_appointment.png)

---

### 📅 Appointment Details & Prescription
Full appointment view with pet info, time slot, vet details, and Zoom link for online visits. Embedded **PDF prescription** with symptoms, diseases, medicines, and advice. Star-rating review system after each appointment.

![Appointment Detail](screenshots/appointment_detail.png)

---

### 📝 Community Blog
Users and vets write and read articles about pet health. Posts show author avatar, name and role (User/Vet).

![Blog](screenshots/blogs.png)

Rich-text editor powered by **TinyMCE** for creating blog posts with formatting, links, and images.

![Write Blog](screenshots/blog_write.png)

---

### 🔍 Symptom Database
Verified symptom articles with tag-based filtering by species. Vets contribute articles, admins verify them. Tags include categories like respiratory, skin, digestive, etc.

![Symptoms](screenshots/symptoms.png)

---

### ➕ Add a Pet
Create detailed pet profiles with species, breed, gender, age, and weight.

![Create Pet](screenshots/create_pet.png)

---

### 🩺 Vet Dashboard
Vet-side profile view with credentials, clinic location on map, and slot management. Separate navigation for vet-specific features.

![Vet Dashboard](screenshots/vet_dashboard.png)

---

### 📆 Vet Appointment Management
Vets see their daily schedule split into Online and Offline appointments, with pet and owner details for each.

![Vet Appointments](screenshots/vet_appointments.png)

---

### Other Features
- **💬 Real-time Chat** — Socket.io powered messaging between pet owners and vets
- **⭐ Vet Reviews** — Star ratings and comments after appointments

### 💳 Stripe Subscriptions
Choose from Basic (monthly) or Premium (yearly) plans. Integrated **Stripe** checkout with payment form.

![Subscription](screenshots/subscription.png)

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- [WhiskerDoc Backend](https://github.com/mehedi-imam241/whisker_doc_backend) running on port 4040

### Environment Variables

Create a `.env.local` file:

```env
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
NEXT_PUBLIC_CLOUDINARY_UPLOAD_PRESET=your_upload_preset
NEXT_PUBLIC_CLOUDINARY_API_LINK=https://api.cloudinary.com/v1_1/your_cloud_name/image/upload
```

### Run Locally

```bash
git clone https://github.com/mehedi-imam241/whisker_doc_frontend.git
cd whisker_doc_frontend
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the app.

