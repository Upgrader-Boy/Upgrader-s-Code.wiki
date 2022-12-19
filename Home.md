<!doctype html>
<html lang="en">

<head>
    <!-- Required meta tags -->
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-EVSTQN3/azprG1Anm3QDgpJLIm9Nao0Yz1ztcQTwFspd3yD65VohhpuuCOmLASjC" crossorigin="anonymous">
    <style>
        nav a:hover {
            background-color: rgb(11, 45, 236);
        }
    </style>

    <title>Bootstrap</title>
</head>

<body>
    <div class="modal-dialog modal-dialog-centered">
        <!-- Login Modal -->
        <div class="modal fade" id="loginModal" tabindex="-1" aria-labelledby="loginModalLabel" aria-hidden="true">
            <div class="modal-dialog">
                <div class="modal-content">
                    <div class="modal-header">
                        <h5 class="modal-title" id="loginModalLabel">Login to Upgrader's Site</h5>
                        <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                    </div>
                    <div class="modal-body">
                        <form>
                            <!-- <div class="mb-3">
                                <label for="LoginInputEmail1" class="form-label">Email address</label>
                                <input type="email" class="form-control" id="LoginInputEmail1" aria-describedby="emailHelp">
                                <div id="emailHelp" class="form-text">We'll never share your email with anyone else.</div>
                            </div>
                            <div class="mb-3">
                                <label for="LoginInputPassword1" class="form-label">Password</label>
                                <input type="password" class="form-control" id="LoginInputPassword1">
                            </div> -->
                            <div class="form-floating mb-3">
                                <input type="email" class="form-control" id="floatingInput" placeholder="name@example.com">
                                <label for="floatingInput">Email-Id</label>
                            </div>
                            <div class="form-floating">
                                <input type="password" class="form-control" id="floatingPassword" placeholder="Password">
                                <label for="floatingPassword">Password</label>
                            </div>
                            <br>
                            <div class="mb-3 form-check">
                                <input type="checkbox" class="form-check-input" id="LoginCheck1">
                                <label class="form-check-label" for="LoginCheck1">Keep me login</label>
                            </div>
                        </form>
                    </div>
                    <div class="modal-footer">
                        <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Close</button>
                        <button type="submit" class="btn btn-primary">Login</button>
                    </div>
                </div>
            </div>
        </div>
    </div>
    <!-- Scrollable modal -->
    <div class="modal-dialog modal-dialog-scrollable">

        <!-- Sign Up Modal -->
        <div class="modal fade" id="staticBackdrop" data-bs-backdrop="static" data-bs-keyboard="false" tabindex="-1" aria-labelledby="staticBackdropLabel" aria-hidden="true">
            <div class="modal-dialog">
                <div class="modal-content">
                    <div class="modal-header">
                        <h5 class="modal-title" id="staticBackdropLabel">Sign Up to Upgrader's Site</h5>
                        <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                    </div>
                    <div class="row">
                        <div class="col">
                            <div class="form-floating mb-3">
                                <input type="text" class="form-control" id="floatingInput" placeholder="First Name">
                                <label for="floatingInput">First Name</label>
                            </div>
                        </div>
                        <div class="col">
                            <div class="form-floating">
                                <input type="text" class="form-control" id="floatingPassword" placeholder="Last Name">
                                <label for="floatingPassword">Last Name</label>
                            </div>
                        </div>
                    </div>
                    <div class="form-floating mb-3">
                        <input type="email" class="form-control" id="floatingInput" placeholder="name@example.com">
                        <label for="floatingInput">Email-Id</label>
                    </div>
                    <div class="row">
                        <div class="col">
                            <div class="form-floating">
                                <input type="password" class="form-control" id="floatingPassword" placeholder="Password">
                                <label for="floatingPassword">Password</label>
                            </div>
                        </div>
                        <div class="col">
                            <div class="form-floating">
                                <input type="password" class="form-control" id="floatingPassword" placeholder="Password">
                                <label for="floatingPassword">Re-enter Password</label>
                            </div>
                        </div>
                    </div>
                    <br>
                    <!-- <div class="modal-body">
                        <div class="row">
                            <div class="col">
                                <input type="text" class="form-control" placeholder="First name" aria-label="First name">
                            </div>
                            <div class="col">
                                <input type="text" class="form-control" placeholder="Last name" aria-label="Last name">
                            </div>
                        </div>
                    </div> -->
                    <!-- <form class="form-floating">
                        <input type="email" class="form-control" id="floatingInputValue" placeholder="name@example.com" value="test@example.com">
                        <label for="floatingInputValue">E-mail ID</label>
                    </form> -->

                    <div class="form-floating">
                        <select class="form-select" id="floatingSelectGrid" aria-label="Floating label select example">
                          <option selected>Gender</option>
                          <option value="1">Male</option>
                          <option value="2">Female</option>
                          <option value="3">Rather not say</option>
                        </select>
                        <label for="floatingSelectGrid">Select your gender</label>
                    </div>
                    <!-- <div class="">
                        <div class="form-check form-check-inline">
                            <input class="form-check-input" type="radio" name="inlineRadioOptions" id="inlineRadio1" value="option1">
                            <label class="form-check-label" for="inlineRadio1">Male</label>
                        </div>
                        <div class="form-check form-check-inline">
                            <input class="form-check-input" type="radio" name="inlineRadioOptions" id="inlineRadio2" value="option2">
                            <label class="form-check-label" for="inlineRadio2">Female</label>
                        </div>
                        <div class="form-check form-check-inline">
                            <input class="form-check-input" type="radio" name="inlineRadioOptions" id="inlineRadio3" value="option3" disabled>
                            <label class="form-check-label" for="inlineRadio3">Rather not say</label>
                        </div>
                    </div> -->
                    <br>
                    <div class="form-check">
                        <input class="form-check-input" type="checkbox" value="" id="flexCheckDefault">
                        <label class="form-check-label" for="flexCheckDefault">
                          Agree with our Terms and conditions.
                        </label>
                    </div>
                    <div class="modal-footer">
                        <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Close</button>
                        <button type="button" class="btn btn-primary">Sign Up</button>
                    </div>
                </div>
            </div>
        </div>
    </div>
    <div class="fixed-top">
        <nav class="navbar navbar-expand-lg navbar-dark bg-dark position-static">
            <div class="container-fluid">
                <img src="https://drive.google.com/file/d/1p7l14wWtkTUxvUPKKw7D20F03EoZDDRh/view?usp=share_link" alt="Upgrader Boy" width="30" height="24">
                <a class="navbar-brand" href="#">Upgrader Boy</a>
                <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
            <span class="navbar-toggler-icon"></span>
          </button>
                <div class="collapse navbar-collapse" id="navbarSupportedContent">
                    <ul class="navbar-nav me-auto mb-2 mb-lg-0">
                        <li class="nav-item">
                            <a class="nav-link active" aria-current="page" href="#">Home</a>
                        </li>
                        <li class="nav-item">
                            <a class="nav-link" href="#">About</a>
                        </li>
                        <li class="nav-item">
                            <a class="nav-link" href="#">Contact Us</a>
                        </li>
                        <li class="nav-item dropdown">
                            <a class="nav-link dropdown-toggle" href="#" id="navbarDropdown" role="button" data-bs-toggle="dropdown" aria-expanded="false">
                  My Gears
                </a>
                            <ul class="dropdown-menu" aria-labelledby="navbarDropdown">
                                <li><a class="dropdown-item" href="#">Blogs</a></li>
                                <li><a class="dropdown-item" href="#">Youtube</a></li>
                                <li>
                                    <hr class="dropdown-divider">
                                </li>
                                <li><a class="dropdown-item" href="#">Social Media</a></li>
                            </ul>
                        </li>
                        <li class="nav-item">
                            <a class="nav-link disabled" href="#" tabindex="-1" aria-disabled="true">Disabled</a>
                        </li>
                    </ul>
                    <div class="mx-2">
                        <div class="btn btn-danger" data-bs-toggle="modal" data-bs-target="#loginModal">Login</div>
                        <div class="btn btn-success" class="btn btn-primary" data-bs-toggle="modal" data-bs-target="#staticBackdrop">Sign Up</div>
                    </div>
                    <form class="d-flex">
                        <input class="form-control me-2" type="search" placeholder="Search" aria-label="Search">
                        <button class="btn btn-outline-success" type="submit">Search</button>
                    </form>
                </div>
            </div>
        </nav>
    </div>

    <!-- <div class="alert alert-info" role="alert">
        A simple info alert—check it out!
    </div> -->

    <nav aria-label="breadcrumb">
        <ol class="breadcrumb">
            <li class="breadcrumb-item"><a href="#">Home</a></li>
            <li class="breadcrumb-item"><a href="#">Library</a></li>
            <li class="breadcrumb-item active" aria-current="page">Data</li>
        </ol>
    </nav>

    <!-- <div class="container"> -->
    <div id="carouselExampleIndicators" class="carousel slide" data-bs-ride="carousel">
        <div class="carousel-indicators">
            <button type="button" data-bs-target="#carouselExampleIndicators" data-bs-slide-to="0" class="active" aria-current="true" aria-label="Slide 1"></button>
            <button type="button" data-bs-target="#carouselExampleIndicators" data-bs-slide-to="1" aria-label="Slide 2"></button>
            <button type="button" data-bs-target="#carouselExampleIndicators" data-bs-slide-to="2" aria-label="Slide 3"></button>
        </div>
        <!-- <div class="carousel-inner">
                <div class="carousel-item active">
                    <img src="https://source.unsplash.com/1400x400/?code,technology,coding,hacking" class="d-block w-100" alt="Python">
                </div>
                <div class="carousel-item active">
                    <img src="https://source.unsplash.com/1400x400/?programming,c,hacking" class="d-block w-100" alt="C language">
                </div>
                <div class="carousel-item active">
                    <img src="https://source.unsplash.com/1400x400/?code,os,hacking" class="d-block w-100" alt="Operating System">
                </div>
                <div class="carousel-item active">
                    <img src="https://source.unsplash.com/1400x400/?code,www,hacking" class="d-block w-100" alt="Web Development">
                </div>
            </div>
            <button class=" carousel-control-prev " type="button " data-bs-target="#carouselExampleIndicators " data-bs-slide="prev ">
          <span class="carousel-control-prev-icon " aria-hidden="true "></span>
          <span class="visually-hidden ">Previous</span>
        </button>
            <button class="carousel-control-next " type="button " data-bs-target="#carouselExampleIndicators " data-bs-slide="next ">
          <span class="carousel-control-next-icon " aria-hidden="true "></span>
          <span class="visually-hidden ">Next</span>
        </button>
        </div>
    </div> -->

        <div id="carouselExampleCaptions" class="carousel slide" data-bs-ride="carousel">
            <div class="carousel-indicators">
                <button type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide-to="0" class="active" aria-current="true" aria-label="Slide 1"></button>
                <button type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide-to="1" aria-label="Slide 2"></button>
                <button type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide-to="2" aria-label="Slide 3"></button>
            </div>
            <div class="carousel-inner">
                <div class="carousel-item active">
                    <img src="https://source.unsplash.com/1400x400/?code" class="d-block w-100" alt="...">
                    <div class="carousel-caption d-none d-md-block">
                        <h5>Python</h5>
                        <p>All notes and study material related to Python.</p>
                    </div>
                </div>
                <div class="carousel-item">
                    <img src="https://source.unsplash.com/1400x400/?code,technology" class="d-block w-100" alt="...">
                    <div class="carousel-caption d-none d-md-block">
                        <h5>C language</h5>
                        <p>All notes and study material related to C language.</p>
                    </div>
                </div>
                <div class="carousel-item">
                    <img src="https://source.unsplash.com/1400x400/?code,technology,coding" class="d-block w-100" alt="...">
                    <div class="carousel-caption d-none d-md-block">
                        <h5>Operating System</h5>
                        <p>All notes and study material related to Operating System.</p>
                    </div>
                </div>
                <div class="carousel-item">
                    <img src="https://source.unsplash.com/1400x400/?code,technology,coding,hacking" class="d-block w-100" alt="...">
                    <div class="carousel-caption d-none d-md-block">
                        <h5>Web Technology</h5>
                        <p>All notes and study material related to Web Technology.</p>
                    </div>
                </div>
                <div class="carousel-item">
                    <img src="https://source.unsplash.com/1400x400/?code,technology,coding,hacking,web" class="d-block w-100" alt="...">
                    <div class="carousel-caption d-none d-md-block">
                        <h5>Java</h5>
                        <p>All notes and study material related to Java.</p>
                    </div>
                </div>
            </div>
            <button class="carousel-control-prev" type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide="prev">
          <span class="carousel-control-prev-icon" aria-hidden="true"></span>
          <span class="visually-hidden">Previous</span>
        </button>
            <button class="carousel-control-next" type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide="next">
          <span class="carousel-control-next-icon" aria-hidden="true"></span>
          <span class="visually-hidden">Next</span>
        </button>
        </div>

        <!-- <div class="container">
        <div class="row g-2">
            <div class="col-6">
                <div class="p-3 border bg-light">
                    <div class="card container" style="width: 18rem; ">
                        <img src="https://drive.google.com/uc?export=download&id=1QD-QnCkkmvlatsJg8dN5W6_V5bXO8cjT " class="card-img-top " alt="Python ">
                        <div class="card-body ">
                            <h5 class="card-title ">Python Course</h5>
                            <p class="card-text ">All notes and study material related to Python.</p>
                            <a href="# " class="d-grid gap-2 btn btn-primary ">Start</a>
                        </div>
                    </div>
                </div>
            </div>
            <div class="col-6">
                <div class="p-3 border bg-light">
                    <div class="card container" style="width: 18rem; ">
                        <img src="https://drive.google.com/uc?export=download&id=1Gl-lhQeiTMslYNkW0V9t6SYVkFYePjNm " class="card-img-top " alt="Python ">
                        <div class="card-body ">
                            <h5 class="card-title ">C language</h5>
                            <p class="card-text ">All notes and study material related to C language.</p>
                            <a href="# " class="d-grid gap-2 btn btn-primary ">Start</a>
                        </div>
                    </div>
                </div>
            </div>
            <div class="col-6">
                <div class="p-3 border bg-light">
                    <div class="card container" style="width: 18rem; ">
                        <img src="https://drive.google.com/uc?export=download&id=1rKN8X16nTXlxdO2dhksTqN3S8cjhuXeS " class="card-img-top " alt="Python ">
                        <div class="card-body ">
                            <h5 class="card-title ">Operating System</h5>
                            <p class="card-text ">All notes and study material related to Operating System.</p>
                            <a href="# " class="d-grid gap-2 btn btn-primary ">Start</a>
                        </div>
                    </div>
                </div>
            </div>
            <div class="col-6">
                <div class="p-3 border bg-light">
                    <div class="card container" style="width: 18rem; ">
                        <img src="https://drive.google.com/uc?export=download&id=14g8c2W4NyCZSHbrVGMwfHcIAMLKaZGAE " class="card-img-top " alt="Python ">
                        <div class="card-body ">
                            <h5 class="card-title ">Web Technology</h5>
                            <p class="card-text ">All notes and study material related to Web Technology.</p>
                            <a href="# " class="d-grid gap-2 btn btn-primary ">Start</a>
                        </div>
                    </div>
                </div>
            </div>
            <div class="col-6">
                <div class="p-3 border bg-light">
                    <div class="card container" style="width: 18rem; ">
                        <img src="https://drive.google.com/uc?export=download&id=14g8c2W4NyCZSHbrVGMwfHcIAMLKaZGAE " class="card-img-top " alt="Python ">
                        <div class="card-body ">
                            <h5 class="card-title ">Web Technology</h5>
                            <p class="card-text ">All notes and study material related to Web Technology.</p>
                            <a href="# " class="d-grid gap-2 btn btn-primary ">Start</a>
                        </div>
                    </div>
                </div>
            </div>
            <div class="col-6">
                <div class="p-3 border bg-light">
                    <div class="card container" style="width: 18rem; ">
                        <img src="https://drive.google.com/uc?export=download&id=14g8c2W4NyCZSHbrVGMwfHcIAMLKaZGAE " class="card-img-top " alt="Python ">
                        <div class="card-body ">
                            <h5 class="card-title ">Web Technology</h5>
                            <p class="card-text ">All notes and study material related to Web Technology.</p>
                            <a href="# " class="d-grid gap-2 btn btn-primary ">Start</a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div> -->

        <!-- <div class="container">
        <div class="row row-cols-2 row-cols-lg-5 g-2 g-lg-3">
            <div class="col">
                <div class="p-3 border bg-light">
                    <div class="card container" style="width: 18rem; ">
                        <img src="https://drive.google.com/uc?export=download&id=1QD-QnCkkmvlatsJg8dN5W6_V5bXO8cjT " class="card-img-top " alt="Python ">
                        <div class="card-body ">
                            <h5 class="card-title ">Python Course</h5>
                            <p class="card-text ">All notes and study material related to Python.</p>
                            <a href="# " class="d-grid gap-2 btn btn-primary ">Start</a>
                        </div>
                    </div>
                </div>
            </div>
            <div class="col">
                <div class="p-3 border bg-light">
                    <div class="card container" style="width: 18rem; ">
                        <img src="https://drive.google.com/uc?export=download&id=1Gl-lhQeiTMslYNkW0V9t6SYVkFYePjNm " class="card-img-top " alt="Python ">
                        <div class="card-body ">
                            <h5 class="card-title ">C language</h5>
                            <p class="card-text ">All notes and study material related to C language.</p>
                            <a href="# " class="d-grid gap-2 btn btn-primary ">Start</a>
                        </div>
                    </div>
                </div>
            </div>
            <div class="col">
                <div class="p-3 border bg-light">
                    <div class="card container" style="width: 18rem; ">
                        <img src="https://drive.google.com/uc?export=download&id=1rKN8X16nTXlxdO2dhksTqN3S8cjhuXeS " class="card-img-top " alt="Python ">
                        <div class="card-body ">
                            <h5 class="card-title ">Operating System</h5>
                            <p class="card-text ">All notes and study material related to Operating System.</p>
                            <a href="# " class="d-grid gap-2 btn btn-primary ">Start</a>
                        </div>
                    </div>
                </div>
            </div>
            <div class="col">
                <div class="p-3 border bg-light">
                    <div class="card container" style="width: 18rem; ">
                        <img src="https://drive.google.com/uc?export=download&id=14g8c2W4NyCZSHbrVGMwfHcIAMLKaZGAE " class="card-img-top " alt="Python ">
                        <div class="card-body ">
                            <h5 class="card-title ">Web Technology</h5>
                            <p class="card-text ">All notes and study material related to Web Technology.</p>
                            <a href="# " class="d-grid gap-2 btn btn-primary ">Start</a>
                        </div>
                    </div>
                </div>
            </div>
            <div class="col">
                <div class="p-3 border bg-light">
                    <div class="card container" style="width: 18rem; ">
                        <img src="https://drive.google.com/uc?export=download&id=14g8c2W4NyCZSHbrVGMwfHcIAMLKaZGAE " class="card-img-top " alt="Python ">
                        <div class="card-body ">
                            <h5 class="card-title ">Web Technology</h5>
                            <p class="card-text ">All notes and study material related to Web Technology.</p>
                            <a href="# " class="d-grid gap-2 btn btn-primary ">Start</a>
                        </div>
                    </div>
                </div>
                <div class="col">
                    <div class="p-3 border bg-light">
                        <div class="card container" style="width: 18rem; ">
                            <img src="https://drive.google.com/uc?export=download&id=14g8c2W4NyCZSHbrVGMwfHcIAMLKaZGAE " class="card-img-top " alt="Python ">
                            <div class="card-body ">
                                <h5 class="card-title ">Web Technology</h5>
                                <p class="card-text ">All notes and study material related to Web Technology.</p>
                                <a href="# " class="d-grid gap-2 btn btn-primary ">Start</a>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div> -->

        <div class="container">
            <div class="row">
                <div class="col">
                    <div class="p-3 border bg-light">
                        <div class="card container" style="width: 18rem; ">
                            <img src="https://drive.google.com/uc?export=download&id=1QD-QnCkkmvlatsJg8dN5W6_V5bXO8cjT " class="card-img-top " alt="Python ">
                            <div class="card-body ">
                                <h5 class="card-title ">Python Course</h5>
                                <p class="card-text ">All notes and study material related to Python.</p>
                                <a href="# " class="d-grid gap-2 btn btn-primary ">Start</a>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="col">
                    <div class="p-3 border bg-light">
                        <div class="card container" style="width: 18rem; ">
                            <img src="https://drive.google.com/uc?export=download&id=1Gl-lhQeiTMslYNkW0V9t6SYVkFYePjNm " class="card-img-top " alt="Python ">
                            <div class="card-body ">
                                <h5 class="card-title ">C language</h5>
                                <p class="card-text ">All notes and study material related to C language.</p>
                                <a href="# " class="d-grid gap-2 btn btn-primary ">Start</a>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="col">
                    <div class="p-3 border bg-light">
                        <div class="card container" style="width: 18rem; ">
                            <img src="https://drive.google.com/uc?export=download&id=1rKN8X16nTXlxdO2dhksTqN3S8cjhuXeS " class="card-img-top " alt="Python ">
                            <div class="card-body ">
                                <h5 class="card-title ">Operating System</h5>
                                <p class="card-text ">All notes and study material related to Operating System.</p>
                                <a href="# " class="d-grid gap-2 btn btn-primary ">Start</a>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="col">
                    <div class="p-3 border bg-light">
                        <div class="card container" style="width: 18rem; ">
                            <img src="https://drive.google.com/uc?export=download&id=14g8c2W4NyCZSHbrVGMwfHcIAMLKaZGAE " class="card-img-top " alt="Python ">
                            <div class="card-body ">
                                <h5 class="card-title ">Web Technology</h5>
                                <p class="card-text ">All notes and study material related to Web Technology.</p>
                                <a href="# " class="d-grid gap-2 btn btn-primary ">Start</a>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="col">
                    <div class="p-3 border bg-light">
                        <div class="card container" style="width: 18rem; ">
                            <img src="https://drive.google.com/uc?export=download&id=14g8c2W4NyCZSHbrVGMwfHcIAMLKaZGAE " class="card-img-top " alt="Python ">
                            <div class="card-body ">
                                <h5 class="card-title ">Web Technology</h5>
                                <p class="card-text ">All notes and study material related to Web Technology.</p>
                                <a href="# " class="d-grid gap-2 btn btn-primary ">Start</a>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="col">
                    <div class="p-3 border bg-light">
                        <div class="card container" style="width: 18rem; ">
                            <img src="https://drive.google.com/uc?export=download&id=14g8c2W4NyCZSHbrVGMwfHcIAMLKaZGAE " class="card-img-top " alt="Python ">
                            <div class="card-body ">
                                <h5 class="card-title ">Web Technology</h5>
                                <p class="card-text ">All notes and study material related to Web Technology.</p>
                                <a href="# " class="d-grid gap-2 btn btn-primary ">Start</a>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <!-- Optional JavaScript; choose one of the two! -->

        <!-- Option 1: Bootstrap Bundle with Popper -->
        <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/js/bootstrap.bundle.min.js " integrity="sha384-MrcW6ZMFYlzcLA8Nl+NtUVF0sA7MsXsP1UyJoMp4YLEuNSfAP+JcXn/tWtIaxVXM " crossorigin="anonymous "></script>

        <!-- Option 2: Separate Popper and Bootstrap JS -->
        <!--
    <script src="https://cdn.jsdelivr.net/npm/@popperjs/core@2.9.2/dist/umd/popper.min.js " integrity="sha384-IQsoLXl5PILFhosVNubq5LC7Qb9DXgDA9i+tQ8Zj3iwWAwPtgFTxbJ8NT4GN1R8p " crossorigin="anonymous "></script>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/js/bootstrap.min.js " integrity="sha384-cVKIPhGWiC2Al4u+LWgxfKTRIcfu0JTxR+EQDz/bgldoEyl4H0zUF0QKbrJ0EcQF " crossorigin="anonymous "></script>
    -->
</body>

</html>