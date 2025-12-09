# -quations-
#include <stdio.h>

// --- Étape 1 : Calcul du PGCD ---
int pgcd(int a, int b) {
    while (b != 0) {
        int r = a % b;
        a = b;
        b = r;
    }
    return a;
}

int main() {
    int a, b, c;

    printf("=== Résolution de l'équation ax + by = c ===\n");
    printf("Entrer a, b et c : ");
    scanf("%d %d %d", &a, &b, &c);

    // ÉTAPE 1 : Calcul du PGCD
    printf("\n--- Étape 1 : Calcul du PGCD ---\n");
    int d = pgcd(a, b);
    printf("PGCD(%d, %d) = %d\n", a, b, d);

    // Vérification d’existence de solutions
    if (c % d != 0) {
        printf("Comme %d ne divise pas %d, il n’y a aucune solution entière.\n", d, c);
        return 0;
    }
    printf("Comme %d divise %d, il existe des solutions entières.\n", d, c);

    // ÉTAPE 2 : Trouver une solution particulière simple
    printf("\n--- Étape 2 : Recherche d'une solution particulière ---\n");
    int x0, y0;
    for (x0 = 0; x0 < b; x0++) {
        if ((c - a * x0) % b == 0) {
            y0 = (c - a * x0) / b;
            break;
        }
    }
    printf("Solution particulière trouvée : x0 = %d, y0 = %d\n", x0, y0);

    // ÉTAPE 3 : Solution générale
    printf("\n--- Étape 3 : Solution générale ---\n");
    printf("Toutes les solutions sont :\n");
    printf("x = %d + %d*k\n", x0, b / d);
    printf("y = %d - %d*k\n", y0, a / d);
    printf("(k est un entier)\n");

    return 0;
}