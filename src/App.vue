<template>
  <div class="carnet-container">
    <h1>Mon carnet d'adresse</h1>

    <form @submit.prevent="ajouterContact" class="formulaire">
      <input 
        v-model="nouveauContact.nom" 
        type="text" 
        placeholder="Nom" 
        required 
      />
      <input 
        v-model="nouveauContact.telephone" 
        type="tel" 
        placeholder="Téléphone" 
        required 
      />
      <input 
        v-model="nouveauContact.email" 
        type="email" 
        placeholder="Email" 
        required 
      />
      <button type="submit">Ajouter le contact</button>
    </form>

    <hr />

    <div class="recherche">
      <input 
        v-model="rechercheQuery" 
        type="text" 
        placeholder="Rechercher un nom..." 
      />
    </div>

    <ul class="liste-contacts">
      <li v-for="contact in contactsFiltres" :key="contact.id" class="contact-item">
        <div class="info">
          <strong>{{ contact.nom }}</strong>
          <span>📞 {{ contact.telephone }}</span>
          <span>✉️ {{ contact.email }}</span>
        </div>
        <button @click="supprimerContact(contact.id)" class="btn-supprimer">
          Supprimer
        </button>
      </li>
    </ul>

    <p v-if="contactsFiltres.length === 0" class="vide">
      Aucun contact trouvé.
    </p>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

// Données initiales / État de l'application
const contacts = ref([
])

// Modèle pour le nouveau contact
const nouveauContact = ref({
  nom: '',
  telephone: '',
  email: ''
})

// Modèle pour la recherche
const rechercheQuery = ref('')

// Propriété calculée (Computed) pour filtrer les contacts en temps réel
const contactsFiltres = computed(() => {
  return contacts.value.filter(contact => 
    contact.nom.toLowerCase().includes(rechercheQuery.value.toLowerCase())
  )
})

// Méthode pour ajouter un contact
const ajouterContact = () => {
  contacts.value.push({
    id: Date.now(), // Génère un ID unique simple
    nom: nouveauContact.value.nom,
    telephone: nouveauContact.value.telephone,
    email: nouveauContact.value.email
  })

  // Réinitialisation du formulaire
  nouveauContact.value.nom = ''
  nouveauContact.value.telephone = ''
  nouveauContact.value.email = ''
}

// Méthode pour supprimer un contact
const supprimerContact = (idA_Supprimer) => {
  contacts.value = contacts.value.filter(c => c.id !== idA_Supprimer)
}
</script>

<style scoped>
.carnet-container {
  max-width: 500px;
  margin: 2rem auto;
  padding: 1rem;
  font-family: sans-serif;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
  border-radius: 8px;
}

h1 {
  text-align: center;
  color: #333;
}

.formulaire, .recherche {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

input {
  padding: 0.5rem;
  border: 1px solid #ccc;
  border-radius: 4px;
}

button {
  background-color: #42b883;
  color: white;
  border: none;
  padding: 0.6rem;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
}

button:hover {
  background-color: #35495e;
}

.liste-contacts {
  list-style: none;
  padding: 0;
}

.contact-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.75rem 0;
  border-bottom: 1px solid #eee;
}

.info {
  display: flex;
  flex-direction: column;
}

.btn-supprimer {
  background-color: #e74c3c;
  padding: 0.3rem 0.6rem;
  font-size: 0.8rem;
}

.btn-supprimer:hover {
  background-color: #c0392b;
}

.vide {
  text-align: center;
  color: #7f8c8d;
  font-style: italic;
}
</style>