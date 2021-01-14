# PHPUnit test:

## Overview:
This extension aims to need zero config and to be highly configurable. If you have php in environment path and phpunit installed with composer or anywhere in your workspace as phpunit*. phar, zero config is needed. It will even fallback to spinning up a self-removing docker container to try and run your tests if it can't find php on your machine.

## Feeatures:

1.	Run tests with one command or hotkey based on open file (*.php or phpunit.xml) and cursor position

a.	"quick pick" window is shown where more complicated selections are needed

2.	Problems pane is populated with errors
3.	Color output
4.	Available commands:

a.	PHPUnit Test

 i.	Tries to do the right thing (test class/method where cursor is or suite if file is phpunit.xml)

b.	PHPUnit Test Nearest

c.	PHPUnit Test Suite

d.	PHPUnit Test Directory

e.	PHPUnit Rerun Last Test

f.	PHPUnit Stop Running Tests

## Manual setup:

•	Install phpunit in your workspace.

•	Common config options:

i.	Launch cmd.exe as normal user and run the following command.

### Fist create a folder on your C drive.

users>mkdir phpunittest

### Then install phpunit there using command line

users>cd phpunittest

users>composer require phpunit/phpunit –dev

## Showing screenshot for installation PHPUnit:
![](https://github.com/ASIFALRAFI00/CSE327.5_Fall_2020_Project_Superman/blob/main/phpunti%20installing_1.png)

### VSCode:

### Open created phpunittest folder by VSCode.
### And for run phpunit we need to follow this command:

### $ Vendor/bin/phpunit

### But frist we need to create new phpunit.xml file and copy following code:

</xml version=”1.0” encoding=” UTF-8”?>

<phpunit bootstrap=”vendor/autoload.php”

colors=”true”

verbose=”true”

stopOnFailure=”true”>

	<testsuits>

		<testsuit name=”unit”>

			<directory>tests/unit</directory>

		</testuit>

	</testsuits>

</phpunit>

And create tests folder and php file for test.

## Testing these login methods:

* `<`?php

* namespace Tests\Feature;

* use App\User;
* use Tests\TestCase;
* use Illuminate\Foundation\Testing\WithoutMiddleware;
* use Illuminate\Foundation\Testing\DatabaseMigrations;
* use Illuminate\Foundation\Testing\DatabaseTransactions;

* class LoginTest extends TestCase
* {
*     use DatabaseTransactions;

*     /**
*      * The login form can be displayed.
*      *
*      * @return void
*      */
*     public function testLoginFormDisplayed()
*     {
*         $response = $this->get('/login');

*         $response->assertStatus(200);
*     }

*     /**
*      * A valid user can be logged in.
*      *
*      * @return void
*      */
*     public function testLoginAValidUser()
*     {
*         $user = factory(User::class)->create();

*         $response = $this->post('/login', [
*             'email' => $user->email,
*             'password' => 'password'
*         ]);

*         $response->assertStatus(302);

*         $this->assertAuthenticatedAs($user);
*     }

*     /**
*      * An invalid user cannot be logged in.
*      *
*      * @return void
*      */
*     public function testDoesNotLoginAnInvalidUser()
*     {
*         $user = factory(User::class)->create();

*         $response = $this->post('/login', [
*             'email' => $user->email,
*             'password' => 'invalid'
*         ]);

*         $response->assertSessionHasErrors();

*         $this->assertGuest();
*     }

* }

