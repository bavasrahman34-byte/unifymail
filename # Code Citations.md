# Code Citations

## License: MIT
https://github.com/keybit-1/Contact-Directory/blob/d0dc03d69f69047d046e89ad2469f9f8e9783309/client/src/index.js
;i3dhfjedfhndbcuhbnwbcjbjhbgjrkrbb
```
I'll show you how to add contact management by **email** and **mobile number**. Since I'm in read-only mode, here's the code to add:

## **Add this to script.js** (in the `MessageStorage` class):

```javascript
// Add after the addCategory method around line 450
addContact(name, email, phone) {
    const data = this.getData();
    
    // Check if contact already exists
    if (data.users.some(u => u.email === email)) {
        return { error: 'Contact with this email already exists' };
    }
    
    const newContact = {
        id: Date.now(),
        name,
        email,
        phone,
        avatar: this.getInitials(name),
        status: 'offline'
    };
    
    data.users.push(newContact);
    this.saveData(data);
    return newContact;
}

getInitials(name) {
    return name.split(' ').map(n => n[0]).join('').toUpperCase();
}

searchContacts(query) {
    const data = this.getData();
    const lowerQuery = query.toLowerCase();
    return data.users.filter(u => 
        u.name.toLowerCase().includes(lowerQuery) ||
        u.email.toLowerCase().includes(lowerQuery) ||
        (u.phone && u.phone.includes(query))
    );
}
```

## **Add to `MessagingHub` class** (in `setupEventListeners` method around line 410):

```javascript
// Add Contact Button
document.getElementById('add-contact-btn').addEventListener('click', () => this.openAddContactModal());

// Add Contact Form
const addContactForm = document.getElementById('add-contact-form');
if (addContactForm) {
    addContactForm.addEventListener('submit', (e) => this.handleAddContact(e));
}

// Close Add Contact Modal
document.getElementById('close-contact-modal-btn')?.addEventListener('click', () => this.closeAddContactModal());
```

## **Add these methods to `MessagingHub` class:**

```javascript
openAddContactModal() {
    const modal = document.getElementById('add-contact-modal');
    if (modal) {
        modal.style.display = 'flex';
        modal.classList.add('active');
    }
}

closeAddContactModal() {
    const modal = document.getElementById('add-contact-modal');
    if (modal) {
        modal.style.display = 'none';
        modal.classList.remove('active');
        document.getElementById('add-contact-form').reset();
    }
}

handleAddContact(e) {
    e.preventDefault();

    const name = document.getElementById('contact-name').value.trim();
    const email = document.getElementById('contact-email').value.trim();
    const phone = document.getElementById('contact-phone').value.trim();

    if (!name || !email) {
        this
```


## License: MIT
https://github.com/keybit-1/Contact-Directory/blob/d0dc03d69f69047d046e89ad2469f9f8e9783309/client/src/index.js

```
I'll show you how to add contact management by **email** and **mobile number**. Since I'm in read-only mode, here's the code to add:

## **Add this to script.js** (in the `MessageStorage` class):

```javascript
// Add after the addCategory method around line 450
addContact(name, email, phone) {
    const data = this.getData();
    
    // Check if contact already exists
    if (data.users.some(u => u.email === email)) {
        return { error: 'Contact with this email already exists' };
    }
    
    const newContact = {
        id: Date.now(),
        name,
        email,
        phone,
        avatar: this.getInitials(name),
        status: 'offline'
    };
    
    data.users.push(newContact);
    this.saveData(data);
    return newContact;
}

getInitials(name) {
    return name.split(' ').map(n => n[0]).join('').toUpperCase();
}

searchContacts(query) {
    const data = this.getData();
    const lowerQuery = query.toLowerCase();
    return data.users.filter(u => 
        u.name.toLowerCase().includes(lowerQuery) ||
        u.email.toLowerCase().includes(lowerQuery) ||
        (u.phone && u.phone.includes(query))
    );
}
```

## **Add to `MessagingHub` class** (in `setupEventListeners` method around line 410):

```javascript
// Add Contact Button
document.getElementById('add-contact-btn').addEventListener('click', () => this.openAddContactModal());

// Add Contact Form
const addContactForm = document.getElementById('add-contact-form');
if (addContactForm) {
    addContactForm.addEventListener('submit', (e) => this.handleAddContact(e));
}

// Close Add Contact Modal
document.getElementById('close-contact-modal-btn')?.addEventListener('click', () => this.closeAddContactModal());
```

## **Add these methods to `MessagingHub` class:**

```javascript
openAddContactModal() {
    const modal = document.getElementById('add-contact-modal');
    if (modal) {
        modal.style.display = 'flex';
        modal.classList.add('active');
    }
}

closeAddContactModal() {
    const modal = document.getElementById('add-contact-modal');
    if (modal) {
        modal.style.display = 'none';
        modal.classList.remove('active');
        document.getElementById('add-contact-form').reset();
    }
}

handleAddContact(e) {
    e.preventDefault();

    const name = document.getElementById('contact-name').value.trim();
    const email = document.getElementById('contact-email').value.trim();
    const phone = document.getElementById('contact-phone').value.trim();

    if (!name || !email) {
        this
```


## License: MIT
https://github.com/keybit-1/Contact-Directory/blob/d0dc03d69f69047d046e89ad2469f9f8e9783309/client/src/index.js

```
I'll show you how to add contact management by **email** and **mobile number**. Since I'm in read-only mode, here's the code to add:

## **Add this to script.js** (in the `MessageStorage` class):

```javascript
// Add after the addCategory method around line 450
addContact(name, email, phone) {
    const data = this.getData();
    
    // Check if contact already exists
    if (data.users.some(u => u.email === email)) {
        return { error: 'Contact with this email already exists' };
    }
    
    const newContact = {
        id: Date.now(),
        name,
        email,
        phone,
        avatar: this.getInitials(name),
        status: 'offline'
    };
    
    data.users.push(newContact);
    this.saveData(data);
    return newContact;
}

getInitials(name) {
    return name.split(' ').map(n => n[0]).join('').toUpperCase();
}

searchContacts(query) {
    const data = this.getData();
    const lowerQuery = query.toLowerCase();
    return data.users.filter(u => 
        u.name.toLowerCase().includes(lowerQuery) ||
        u.email.toLowerCase().includes(lowerQuery) ||
        (u.phone && u.phone.includes(query))
    );
}
```

## **Add to `MessagingHub` class** (in `setupEventListeners` method around line 410):

```javascript
// Add Contact Button
document.getElementById('add-contact-btn').addEventListener('click', () => this.openAddContactModal());

// Add Contact Form
const addContactForm = document.getElementById('add-contact-form');
if (addContactForm) {
    addContactForm.addEventListener('submit', (e) => this.handleAddContact(e));
}

// Close Add Contact Modal
document.getElementById('close-contact-modal-btn')?.addEventListener('click', () => this.closeAddContactModal());
```

## **Add these methods to `MessagingHub` class:**

```javascript
openAddContactModal() {
    const modal = document.getElementById('add-contact-modal');
    if (modal) {
        modal.style.display = 'flex';
        modal.classList.add('active');
    }
}

closeAddContactModal() {
    const modal = document.getElementById('add-contact-modal');
    if (modal) {
        modal.style.display = 'none';
        modal.classList.remove('active');
        document.getElementById('add-contact-form').reset();
    }
}

handleAddContact(e) {
    e.preventDefault();

    const name = document.getElementById('contact-name').value.trim();
    const email = document.getElementById('contact-email').value.trim();
    const phone = document.getElementById('contact-phone').value.trim();

    if (!name || !email) {
        this
```


## License: MIT
https://github.com/keybit-1/Contact-Directory/blob/d0dc03d69f69047d046e89ad2469f9f8e9783309/client/src/index.js

```
I'll show you how to add contact management by **email** and **mobile number**. Since I'm in read-only mode, here's the code to add:

## **Add this to script.js** (in the `MessageStorage` class):

```javascript
// Add after the addCategory method around line 450
addContact(name, email, phone) {
    const data = this.getData();
    
    // Check if contact already exists
    if (data.users.some(u => u.email === email)) {
        return { error: 'Contact with this email already exists' };
    }
    
    const newContact = {
        id: Date.now(),
        name,
        email,
        phone,
        avatar: this.getInitials(name),
        status: 'offline'
    };
    
    data.users.push(newContact);
    this.saveData(data);
    return newContact;
}

getInitials(name) {
    return name.split(' ').map(n => n[0]).join('').toUpperCase();
}

searchContacts(query) {
    const data = this.getData();
    const lowerQuery = query.toLowerCase();
    return data.users.filter(u => 
        u.name.toLowerCase().includes(lowerQuery) ||
        u.email.toLowerCase().includes(lowerQuery) ||
        (u.phone && u.phone.includes(query))
    );
}
```

## **Add to `MessagingHub` class** (in `setupEventListeners` method around line 410):

```javascript
// Add Contact Button
document.getElementById('add-contact-btn').addEventListener('click', () => this.openAddContactModal());

// Add Contact Form
const addContactForm = document.getElementById('add-contact-form');
if (addContactForm) {
    addContactForm.addEventListener('submit', (e) => this.handleAddContact(e));
}

// Close Add Contact Modal
document.getElementById('close-contact-modal-btn')?.addEventListener('click', () => this.closeAddContactModal());
```

## **Add these methods to `MessagingHub` class:**

```javascript
openAddContactModal() {
    const modal = document.getElementById('add-contact-modal');
    if (modal) {
        modal.style.display = 'flex';
        modal.classList.add('active');
    }
}

closeAddContactModal() {
    const modal = document.getElementById('add-contact-modal');
    if (modal) {
        modal.style.display = 'none';
        modal.classList.remove('active');
        document.getElementById('add-contact-form').reset();
    }
}

handleAddContact(e) {
    e.preventDefault();

    const name = document.getElementById('contact-name').value.trim();
    const email = document.getElementById('contact-email').value.trim();
    const phone = document.getElementById('contact-phone').value.trim();

    if (!name || !email) {
        this
```


## License: MIT
https://github.com/keybit-1/Contact-Directory/blob/d0dc03d69f69047d046e89ad2469f9f8e9783309/client/src/index.js

```
I'll show you how to add contact management by **email** and **mobile number**. Since I'm in read-only mode, here's the code to add:

## **Add this to script.js** (in the `MessageStorage` class):

```javascript
// Add after the addCategory method around line 450
addContact(name, email, phone) {
    const data = this.getData();
    
    // Check if contact already exists
    if (data.users.some(u => u.email === email)) {
        return { error: 'Contact with this email already exists' };
    }
    
    const newContact = {
        id: Date.now(),
        name,
        email,
        phone,
        avatar: this.getInitials(name),
        status: 'offline'
    };
    
    data.users.push(newContact);
    this.saveData(data);
    return newContact;
}

getInitials(name) {
    return name.split(' ').map(n => n[0]).join('').toUpperCase();
}

searchContacts(query) {
    const data = this.getData();
    const lowerQuery = query.toLowerCase();
    return data.users.filter(u => 
        u.name.toLowerCase().includes(lowerQuery) ||
        u.email.toLowerCase().includes(lowerQuery) ||
        (u.phone && u.phone.includes(query))
    );
}
```

## **Add to `MessagingHub` class** (in `setupEventListeners` method around line 410):

```javascript
// Add Contact Button
document.getElementById('add-contact-btn').addEventListener('click', () => this.openAddContactModal());

// Add Contact Form
const addContactForm = document.getElementById('add-contact-form');
if (addContactForm) {
    addContactForm.addEventListener('submit', (e) => this.handleAddContact(e));
}

// Close Add Contact Modal
document.getElementById('close-contact-modal-btn')?.addEventListener('click', () => this.closeAddContactModal());
```

## **Add these methods to `MessagingHub` class:**

```javascript
openAddContactModal() {
    const modal = document.getElementById('add-contact-modal');
    if (modal) {
        modal.style.display = 'flex';
        modal.classList.add('active');
    }
}

closeAddContactModal() {
    const modal = document.getElementById('add-contact-modal');
    if (modal) {
        modal.style.display = 'none';
        modal.classList.remove('active');
        document.getElementById('add-contact-form').reset();
    }
}

handleAddContact(e) {
    e.preventDefault();

    const name = document.getElementById('contact-name').value.trim();
    const email = document.getElementById('contact-email').value.trim();
    const phone = document.getElementById('contact-phone').value.trim();

    if (!name || !email) {
        this
```


## License: MIT
https://github.com/keybit-1/Contact-Directory/blob/d0dc03d69f69047d046e89ad2469f9f8e9783309/client/src/index.js

```
I'll show you how to add contact management by **email** and **mobile number**. Since I'm in read-only mode, here's the code to add:

## **Add this to script.js** (in the `MessageStorage` class):

```javascript
// Add after the addCategory method around line 450
addContact(name, email, phone) {
    const data = this.getData();
    
    // Check if contact already exists
    if (data.users.some(u => u.email === email)) {
        return { error: 'Contact with this email already exists' };
    }
    
    const newContact = {
        id: Date.now(),
        name,
        email,
        phone,
        avatar: this.getInitials(name),
        status: 'offline'
    };
    
    data.users.push(newContact);
    this.saveData(data);
    return newContact;
}

getInitials(name) {
    return name.split(' ').map(n => n[0]).join('').toUpperCase();
}

searchContacts(query) {
    const data = this.getData();
    const lowerQuery = query.toLowerCase();
    return data.users.filter(u => 
        u.name.toLowerCase().includes(lowerQuery) ||
        u.email.toLowerCase().includes(lowerQuery) ||
        (u.phone && u.phone.includes(query))
    );
}
```

## **Add to `MessagingHub` class** (in `setupEventListeners` method around line 410):

```javascript
// Add Contact Button
document.getElementById('add-contact-btn').addEventListener('click', () => this.openAddContactModal());

// Add Contact Form
const addContactForm = document.getElementById('add-contact-form');
if (addContactForm) {
    addContactForm.addEventListener('submit', (e) => this.handleAddContact(e));
}

// Close Add Contact Modal
document.getElementById('close-contact-modal-btn')?.addEventListener('click', () => this.closeAddContactModal());
```

## **Add these methods to `MessagingHub` class:**

```javascript
openAddContactModal() {
    const modal = document.getElementById('add-contact-modal');
    if (modal) {
        modal.style.display = 'flex';
        modal.classList.add('active');
    }
}

closeAddContactModal() {
    const modal = document.getElementById('add-contact-modal');
    if (modal) {
        modal.style.display = 'none';
        modal.classList.remove('active');
        document.getElementById('add-contact-form').reset();
    }
}

handleAddContact(e) {
    e.preventDefault();

    const name = document.getElementById('contact-name').value.trim();
    const email = document.getElementById('contact-email').value.trim();
    const phone = document.getElementById('contact-phone').value.trim();

    if (!name || !email) {
        this
```


## License: MIT
https://github.com/keybit-1/Contact-Directory/blob/d0dc03d69f69047d046e89ad2469f9f8e9783309/client/src/index.js

```
I'll show you how to add contact management by **email** and **mobile number**. Since I'm in read-only mode, here's the code to add:

## **Add this to script.js** (in the `MessageStorage` class):

```javascript
// Add after the addCategory method around line 450
addContact(name, email, phone) {
    const data = this.getData();
    
    // Check if contact already exists
    if (data.users.some(u => u.email === email)) {
        return { error: 'Contact with this email already exists' };
    }
    
    const newContact = {
        id: Date.now(),
        name,
        email,
        phone,
        avatar: this.getInitials(name),
        status: 'offline'
    };
    
    data.users.push(newContact);
    this.saveData(data);
    return newContact;
}

getInitials(name) {
    return name.split(' ').map(n => n[0]).join('').toUpperCase();
}

searchContacts(query) {
    const data = this.getData();
    const lowerQuery = query.toLowerCase();
    return data.users.filter(u => 
        u.name.toLowerCase().includes(lowerQuery) ||
        u.email.toLowerCase().includes(lowerQuery) ||
        (u.phone && u.phone.includes(query))
    );
}
```

## **Add to `MessagingHub` class** (in `setupEventListeners` method around line 410):

```javascript
// Add Contact Button
document.getElementById('add-contact-btn').addEventListener('click', () => this.openAddContactModal());

// Add Contact Form
const addContactForm = document.getElementById('add-contact-form');
if (addContactForm) {
    addContactForm.addEventListener('submit', (e) => this.handleAddContact(e));
}

// Close Add Contact Modal
document.getElementById('close-contact-modal-btn')?.addEventListener('click', () => this.closeAddContactModal());
```

## **Add these methods to `MessagingHub` class:**

```javascript
openAddContactModal() {
    const modal = document.getElementById('add-contact-modal');
    if (modal) {
        modal.style.display = 'flex';
        modal.classList.add('active');
    }
}

closeAddContactModal() {
    const modal = document.getElementById('add-contact-modal');
    if (modal) {
        modal.style.display = 'none';
        modal.classList.remove('active');
        document.getElementById('add-contact-form').reset();
    }
}

handleAddContact(e) {
    e.preventDefault();

    const name = document.getElementById('contact-name').value.trim();
    const email = document.getElementById('contact-email').value.trim();
    const phone = document.getElementById('contact-phone').value.trim();

    if (!name || !email) {
        this
```


## License: MIT
https://github.com/keybit-1/Contact-Directory/blob/d0dc03d69f69047d046e89ad2469f9f8e9783309/client/src/index.js

```
I'll show you how to add contact management by **email** and **mobile number**. Since I'm in read-only mode, here's the code to add:

## **Add this to script.js** (in the `MessageStorage` class):

```javascript
// Add after the addCategory method around line 450
addContact(name, email, phone) {
    const data = this.getData();
    
    // Check if contact already exists
    if (data.users.some(u => u.email === email)) {
        return { error: 'Contact with this email already exists' };
    }
    
    const newContact = {
        id: Date.now(),
        name,
        email,
        phone,
        avatar: this.getInitials(name),
        status: 'offline'
    };
    
    data.users.push(newContact);
    this.saveData(data);
    return newContact;
}

getInitials(name) {
    return name.split(' ').map(n => n[0]).join('').toUpperCase();
}

searchContacts(query) {
    const data = this.getData();
    const lowerQuery = query.toLowerCase();
    return data.users.filter(u => 
        u.name.toLowerCase().includes(lowerQuery) ||
        u.email.toLowerCase().includes(lowerQuery) ||
        (u.phone && u.phone.includes(query))
    );
}
```

## **Add to `MessagingHub` class** (in `setupEventListeners` method around line 410):

```javascript
// Add Contact Button
document.getElementById('add-contact-btn').addEventListener('click', () => this.openAddContactModal());

// Add Contact Form
const addContactForm = document.getElementById('add-contact-form');
if (addContactForm) {
    addContactForm.addEventListener('submit', (e) => this.handleAddContact(e));
}

// Close Add Contact Modal
document.getElementById('close-contact-modal-btn')?.addEventListener('click', () => this.closeAddContactModal());
```

## **Add these methods to `MessagingHub` class:**

```javascript
openAddContactModal() {
    const modal = document.getElementById('add-contact-modal');
    if (modal) {
        modal.style.display = 'flex';
        modal.classList.add('active');
    }
}

closeAddContactModal() {
    const modal = document.getElementById('add-contact-modal');
    if (modal) {
        modal.style.display = 'none';
        modal.classList.remove('active');
        document.getElementById('add-contact-form').reset();
    }
}

handleAddContact(e) {
    e.preventDefault();

    const name = document.getElementById('contact-name').value.trim();
    const email = document.getElementById('contact-email').value.trim();
    const phone = document.getElementById('contact-phone').value.trim();

    if (!name || !email) {
        this.showNot
```


## License: unknown
https://github.com/ForumMannen/Stripe-Svelte/blob/34e04e1cd26027726988b725dac7249eb38742de/client/src/components/Modal.svelte

```
I'll show you how to add contact management by **email** and **mobile number**. Since I'm in read-only mode, here's the code to add:

## **Add this to script.js** (in the `MessageStorage` class):

```javascript
// Add after the addCategory method around line 450
addContact(name, email, phone) {
    const data = this.getData();
    
    // Check if contact already exists
    if (data.users.some(u => u.email === email)) {
        return { error: 'Contact with this email already exists' };
    }
    
    const newContact = {
        id: Date.now(),
        name,
        email,
        phone,
        avatar: this.getInitials(name),
        status: 'offline'
    };
    
    data.users.push(newContact);
    this.saveData(data);
    return newContact;
}

getInitials(name) {
    return name.split(' ').map(n => n[0]).join('').toUpperCase();
}

searchContacts(query) {
    const data = this.getData();
    const lowerQuery = query.toLowerCase();
    return data.users.filter(u => 
        u.name.toLowerCase().includes(lowerQuery) ||
        u.email.toLowerCase().includes(lowerQuery) ||
        (u.phone && u.phone.includes(query))
    );
}
```

## **Add to `MessagingHub` class** (in `setupEventListeners` method around line 410):

```javascript
// Add Contact Button
document.getElementById('add-contact-btn').addEventListener('click', () => this.openAddContactModal());

// Add Contact Form
const addContactForm = document.getElementById('add-contact-form');
if (addContactForm) {
    addContactForm.addEventListener('submit', (e) => this.handleAddContact(e));
}

// Close Add Contact Modal
document.getElementById('close-contact-modal-btn')?.addEventListener('click', () => this.closeAddContactModal());
```

## **Add these methods to `MessagingHub` class:**

```javascript
openAddContactModal() {
    const modal = document.getElementById('add-contact-modal');
    if (modal) {
        modal.style.display = 'flex';
        modal.classList.add('active');
    }
}

closeAddContactModal() {
    const modal = document.getElementById('add-contact-modal');
    if (modal) {
        modal.style.display = 'none';
        modal.classList.remove('active');
        document.getElementById('add-contact-form').reset();
    }
}

handleAddContact(e) {
    e.preventDefault();

    const name = document.getElementById('contact-name').value.trim();
    const email = document.getElementById('contact-email').value.trim();
    const phone = document.getElementById('contact-phone').value.trim();

    if (!name || !email) {
        this.showNotification('Name and email are required!', 'warning');
        return;
    }

    // Validate email format
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if (!emailRegex.test(email)) {
        this.showNotification('Please enter a valid email address!', 'error');
        return;
    }

    // Validate phone format (optional but if provided, should be valid)
    if (phone && !/^[\d\s\-\+\(\)]{10,}$/.test(phone)) {
        this.showNotification('Please enter a valid phone number!', 'error');
        return;
    }

    const result = this.storage.addContact(name, email, phone);
    
    if (result.error) {
        this.showNotification(result.error, 'error');
    } else {
        this.showNotification(`✅ Contact ${name} added successfully!`, 'success');
        this.renderUsers();
        this.populateComposeForm();
        this.closeAddContactModal();
    }
}
```

## **Add this HTML modal to index.html** (add before `</body>`):

```html
<!-- Add Contact Modal -->
<div id="add-contact-modal" class="modal" style="display: none;">
    <div class="modal-content" style="max-width: 400px;">
        <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; padding-bottom: 15px; border-bottom: 1px solid rgba(255,255,255,0.1);">
            <h3 style="margin: 0; font-size: 1.3rem;">Add New Contact</h3>
            <button id="close-contact-modal-btn" style="background: none; border: none; color: #fff; font-size: 1.5rem; cursor: pointer;">&times;</button>
        </div>

        <form id="add-contact-form">
            <div style="margin-bottom: 15px;">
                <label for="contact-name" style="display: block; margin-bottom: 5px; font-size: 0.9rem;">Full Name *</label>
                <input type="text" id="contact-name" placeholder="e.g., John Doe" required
                    style="width: 100%; padding: 10px; border: 1px solid rgba(255,255,255,0.2); border-radius: 6px; background: rgba(0,0,0,0.2); color: #fff; box-sizing: border-box;">
            </div>

            <div style="margin-bottom: 15px;">
                <label for="contact-email" style="display: block; margin-bottom: 5px; font-size: 0.9rem;">Gmail/Email * 📧</label>
                <input type="email" id="contact-email" placeholder="e.g., john@gmail.com" required
                    style="width: 100%; padding: 10px; border: 1px solid rgba(255,255,255,0.2); border-radius: 6px; background: rgba(0,0,0,0.2); color: #fff; box-sizing: border-box;">
            </div>

            <div style="margin-bottom: 20px;">
                <label for="contact-phone" style="display: block; margin-bottom: 5px; font-size: 0.9rem;">Mobile Number 📱</label>
                <input type="tel" id="contact-phone" placeholder="e.g., +1 234-567-8900"
                    style="width: 100%; padding: 10px; border: 1px solid rgba(255,255,255,0.2); border-radius: 6px; background: rgba(0,0,0,0.2); color: #fff; box-sizing: border-box;">
            </div>

            <div style="display: flex; gap: 10px;">
                <button type="submit" style="flex: 1; padding: 10px; background: linear-gradient(135deg, #6366f1, #8b5cf6); border: none; border-radius: 6px; color: white; font-weight: 600; cursor: pointer;">
                    ✅ Add Contact
                </button>
                <button type="button" id="cancel-contact-btn" onclick="document.getElementById('add-contact-modal').style.display='none'" style="flex: 1; padding: 10px; background: rgba(255,255,255,0.1); border: 1px solid rgba(255,255,255,0.2); border-radius: 6px; color: white; cursor: pointer;">
                    Cancel
                </button>
            </div>
        </form>
    </div>
</div>

<style>
    .modal {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background: rgba(0, 0, 0, 0.7);
        display: flex;
        justify-content: center;
        align-items: center;
        z-index: 3000;
    }

    .modal-content {
        background: linear-gradient(135deg, rgba(30, 30, 50, 0.95), rgba(40, 40, 70, 0.95));
        border: 1px solid rgba(255, 255, 255, 0
```


## License: MIT
https://github.com/Draaft-io/chrome-extension/blob/a5fc99adc1b59a513669e584f216325c1d2b8b65/lib/style.css

```
I'll show you how to add contact management by **email** and **mobile number**. Since I'm in read-only mode, here's the code to add:

## **Add this to script.js** (in the `MessageStorage` class):

```javascript
// Add after the addCategory method around line 450
addContact(name, email, phone) {
    const data = this.getData();
    
    // Check if contact already exists
    if (data.users.some(u => u.email === email)) {
        return { error: 'Contact with this email already exists' };
    }
    
    const newContact = {
        id: Date.now(),
        name,
        email,
        phone,
        avatar: this.getInitials(name),
        status: 'offline'
    };
    
    data.users.push(newContact);
    this.saveData(data);
    return newContact;
}

getInitials(name) {
    return name.split(' ').map(n => n[0]).join('').toUpperCase();
}

searchContacts(query) {
    const data = this.getData();
    const lowerQuery = query.toLowerCase();
    return data.users.filter(u => 
        u.name.toLowerCase().includes(lowerQuery) ||
        u.email.toLowerCase().includes(lowerQuery) ||
        (u.phone && u.phone.includes(query))
    );
}
```

## **Add to `MessagingHub` class** (in `setupEventListeners` method around line 410):

```javascript
// Add Contact Button
document.getElementById('add-contact-btn').addEventListener('click', () => this.openAddContactModal());

// Add Contact Form
const addContactForm = document.getElementById('add-contact-form');
if (addContactForm) {
    addContactForm.addEventListener('submit', (e) => this.handleAddContact(e));
}

// Close Add Contact Modal
document.getElementById('close-contact-modal-btn')?.addEventListener('click', () => this.closeAddContactModal());
```

## **Add these methods to `MessagingHub` class:**

```javascript
openAddContactModal() {
    const modal = document.getElementById('add-contact-modal');
    if (modal) {
        modal.style.display = 'flex';
        modal.classList.add('active');
    }
}

closeAddContactModal() {
    const modal = document.getElementById('add-contact-modal');
    if (modal) {
        modal.style.display = 'none';
        modal.classList.remove('active');
        document.getElementById('add-contact-form').reset();
    }
}

handleAddContact(e) {
    e.preventDefault();

    const name = document.getElementById('contact-name').value.trim();
    const email = document.getElementById('contact-email').value.trim();
    const phone = document.getElementById('contact-phone').value.trim();

    if (!name || !email) {
        this.showNotification('Name and email are required!', 'warning');
        return;
    }

    // Validate email format
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if (!emailRegex.test(email)) {
        this.showNotification('Please enter a valid email address!', 'error');
        return;
    }

    // Validate phone format (optional but if provided, should be valid)
    if (phone && !/^[\d\s\-\+\(\)]{10,}$/.test(phone)) {
        this.showNotification('Please enter a valid phone number!', 'error');
        return;
    }

    const result = this.storage.addContact(name, email, phone);
    
    if (result.error) {
        this.showNotification(result.error, 'error');
    } else {
        this.showNotification(`✅ Contact ${name} added successfully!`, 'success');
        this.renderUsers();
        this.populateComposeForm();
        this.closeAddContactModal();
    }
}
```

## **Add this HTML modal to index.html** (add before `</body>`):

```html
<!-- Add Contact Modal -->
<div id="add-contact-modal" class="modal" style="display: none;">
    <div class="modal-content" style="max-width: 400px;">
        <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; padding-bottom: 15px; border-bottom: 1px solid rgba(255,255,255,0.1);">
            <h3 style="margin: 0; font-size: 1.3rem;">Add New Contact</h3>
            <button id="close-contact-modal-btn" style="background: none; border: none; color: #fff; font-size: 1.5rem; cursor: pointer;">&times;</button>
        </div>

        <form id="add-contact-form">
            <div style="margin-bottom: 15px;">
                <label for="contact-name" style="display: block; margin-bottom: 5px; font-size: 0.9rem;">Full Name *</label>
                <input type="text" id="contact-name" placeholder="e.g., John Doe" required
                    style="width: 100%; padding: 10px; border: 1px solid rgba(255,255,255,0.2); border-radius: 6px; background: rgba(0,0,0,0.2); color: #fff; box-sizing: border-box;">
            </div>

            <div style="margin-bottom: 15px;">
                <label for="contact-email" style="display: block; margin-bottom: 5px; font-size: 0.9rem;">Gmail/Email * 📧</label>
                <input type="email" id="contact-email" placeholder="e.g., john@gmail.com" required
                    style="width: 100%; padding: 10px; border: 1px solid rgba(255,255,255,0.2); border-radius: 6px; background: rgba(0,0,0,0.2); color: #fff; box-sizing: border-box;">
            </div>

            <div style="margin-bottom: 20px;">
                <label for="contact-phone" style="display: block; margin-bottom: 5px; font-size: 0.9rem;">Mobile Number 📱</label>
                <input type="tel" id="contact-phone" placeholder="e.g., +1 234-567-8900"
                    style="width: 100%; padding: 10px; border: 1px solid rgba(255,255,255,0.2); border-radius: 6px; background: rgba(0,0,0,0.2); color: #fff; box-sizing: border-box;">
            </div>

            <div style="display: flex; gap: 10px;">
                <button type="submit" style="flex: 1; padding: 10px; background: linear-gradient(135deg, #6366f1, #8b5cf6); border: none; border-radius: 6px; color: white; font-weight: 600; cursor: pointer;">
                    ✅ Add Contact
                </button>
                <button type="button" id="cancel-contact-btn" onclick="document.getElementById('add-contact-modal').style.display='none'" style="flex: 1; padding: 10px; background: rgba(255,255,255,0.1); border: 1px solid rgba(255,255,255,0.2); border-radius: 6px; color: white; cursor: pointer;">
                    Cancel
                </button>
            </div>
        </form>
    </div>
</div>

<style>
    .modal {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background: rgba(0, 0, 0, 0.7);
        display: flex;
        justify-content: center;
        align-items: center;
        z-index: 3000;
    }

    .modal-content {
        background: linear-gradient(135deg, rgba(30, 30, 50, 0.95), rgba(40, 40, 70, 0.95));
        border: 1px solid rgba(255, 255, 255, 0.1);
        border-radius
```

