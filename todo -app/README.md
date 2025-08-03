# 📝 Todo List App with Docker & Kubernetes

هذا مشروع Todo List بسيط يتكون من واجهة Frontend وخادم Backend، مُصمم بالكامل لاستخدام تقنيات DevOps مثل Docker وKubernetes.

---

## 🚀 مميزات المشروع

- تطبيق Todo يعمل بشكل كامل (Frontend + Backend)
- حاويات Docker مخصصة لكل جزء
- إدارة وتشغيل كامل باستخدام Kubernetes (Minikube)
- خدمة NodePort للوصول من المتصفح
- إمكانية التوسع وربط CI/CD في المستقبل

---

## 🧰 التقنيات المستخدمة

| الطبقة | التقنية |
|--------|---------|
| Git & GitHub | لإدارة الإصدارات ومشاركة الكود |
| Docker | لبناء وتشغيل الحاويات |
| Kubernetes (Minikube) | لتنسيق ونشر التطبيق |
| Node.js / React | كمثال لتطبيق عملي (حسب الكود الأساسي) |

---

## 📁 هيكل المشروع

```bash
todo-list-k8s/
├── backend/                   # كود الباك إند
│   └── server.js
├── frontend/                  # كود الفرونت إند
│   └── ...
├── backend.deployment.yaml    # نشر الباك إند في K8s
├── frontend.deployment.yaml   # نشر الفرونت إند في K8s
├── README.md                  # ملف التوثيق ده