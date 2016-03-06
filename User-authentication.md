# User authentication


## Define login action 
Create a login action in UsersController and change template in 'Builder/signin', as follows:
```php
class UsersController extends AppController {
    ...
    public function login() {
        if ($this->request->is('post')) {
            $user = $this->Auth->identify();
            if ($user) {
                $this->Auth->setUser($user);
                return $this->redirect($this->Auth->redirectUrl());
            }
            $this->Flash->error(__('Your username or password is incorrect.'));
        }
        // Set signin layout from Builder
        $this->viewBuilder()->layout('Builder/signin');
    }
    ...
}
```
## Define login template
Create simple template login.ctp and save it in scr/Template/Users.
```php
<?= $this->Flash->render('auth') ?>
<?= $this->Form->create() ?>
<h2 class="form-signin-heading"><?= __('Please sign in') ?></h2>
<?= $this->Form->input('email') ?>
<?= $this->Form->input('password') ?>
<?= $this->Form->button(__('Sign in'), ['class' => 'btn btn-primary btn-lg btn-block']); ?>
<?= $this->Form->end() ?>
```