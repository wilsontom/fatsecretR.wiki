Installation
---

To install directly from GitHub;

```R
install.packages("devtools")
devtools::install_github("wilsontom/fatsecretR")
```

To install from source;

```sh
git clone https://github.com/wilsontom/fatsecretR
R CMD build fatsecretR
R CMD INSTALL fatsecretR_0.1.0.gz
```

API Keys
---

Once you have installed `fatsecretR` you will also need to register as an API user with [fatsecret](https://platform.fatsecret.com/api/). Once you have registered you will receive a `Consumer Key` and `Shared Secret`. Both of these keys should be kept private at all times.  

