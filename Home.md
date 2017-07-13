Welcome to the Bighorns science wiki!

# Building a VM on Atmosphere

After you're signed up and have access to Atmosphere, you can launch instances with software ready to do the analyses.

In Atmosphere, we have `ez` installation scripts for installing a few critical software (R and Python, Singularity and Docker)

Install Anaconda Python with R:

```
ezj -R -3
```

```
conda install -c r r-essentials
```

Install Docker:

```
ezd
```

Install Singularity:

```
ezs
```

