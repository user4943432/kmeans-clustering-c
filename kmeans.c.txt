#include <stdio.h>
#include <stdlib.h>
#include <math.h>

#define MAX_POINTS 100
#define MAX_CLUSTERS 20
#define MAX_ITERATIONS 100
#define EPSILON 0.0001

/* Структура двумерной точки и номера её кластера */
typedef struct {
    double x;
    double y;
    int cluster;
} Point;

/* Структура координат центра (центроида) кластера */
typedef struct {
    double x;
    double y;
} Centroid;

/* Вычисление евклидова расстояния между двумя точками */
double calculate_distance(double x1, double y1, double x2, double y2) {
    double dx = x1 - x2;
    double dy = y1 - y2;
    return sqrt(dx * dx + dy * dy);
}

/* Инициализация начальных центроидов первыми K точками */
void initialize_centroids(Point points[], Centroid centroids[], int k) {
    for (int i = 0; i < k; i++) {
        centroids[i].x = points[i].x;
        centroids[i].y = points[i].y;
    }
}

/* Распределение точек по ближайшим кластерам (возвращает 1 при изменениях) */
int assign_clusters(Point points[], int n, Centroid centroids[], int k) {
    int changed = 0;
    for (int i = 0; i < n; i++) {
        int best_cluster = 0;
        double min_dist = calculate_distance(points[i].x, points[i].y,
                                             centroids[0].x, centroids[0].y);
        for (int j = 1; j < k; j++) {
            double dist = calculate_distance(points[i].x, points[i].y,
                                             centroids[j].x, centroids[j].y);
            if (dist < min_dist) {
                min_dist = dist;
                best_cluster = j;
            }
        }
        if (points[i].cluster != best_cluster) {
            points[i].cluster = best_cluster;
            changed = 1;
        }
    }
    return changed;
}

/* Пересчёт координат центроидов (возвращает максимальный сдвиг центров) */
double update_centroids(Point points[], int n, Centroid centroids[], int k) {
    double sum_x[MAX_CLUSTERS] = {0.0};
    double sum_y[MAX_CLUSTERS] = {0.0};
    int count[MAX_CLUSTERS] = {0};

    for (int i = 0; i < n; i++) {
        int c = points[i].cluster;
        sum_x[c] += points[i].x;
        sum_y[c] += points[i].y;
        count[c]++;
    }

    double max_shift = 0.0;
    for (int j = 0; j < k; j++) {
        double new_x, new_y;
        if (count[j] > 0) {
            new_x = sum_x[j] / count[j];
            new_y = sum_y[j] / count[j];
        } else {
            /* Обработка пустого кластера: перенос в самую удалённую точку */
            int farthest_idx = 0;
            double max_dist = -1.0;
            for (int i = 0; i < n; i++) {
                int c = points[i].cluster;
                double d = calculate_distance(points[i].x, points[i].y,
                                              centroids[c].x, centroids[c].y);
                if (d > max_dist) {
                    max_dist = d;
                    farthest_idx = i;
                }
            }
            new_x = points[farthest_idx].x;
            new_y = points[farthest_idx].y;
        }
        double shift = calculate_distance(centroids[j].x, centroids[j].y, new_x, new_y);
        if (shift > max_shift) max_shift = shift;
        centroids[j].x = new_x;
        centroids[j].y = new_y;
    }
    return max_shift;
}

/* Основной цикл алгоритма k-means */
int k_means(Point points[], int n, Centroid centroids[], int k) {
    initialize_centroids(points, centroids, k);
    int iteration = 0;
    while (iteration < MAX_ITERATIONS) {
        iteration++;
        int changed = assign_clusters(points, n, centroids, k);
        double max_shift = update_centroids(points, n, centroids, k);
        if (!changed && max_shift < EPSILON) break;
    }
    return iteration;
}

/* Расчёт внутрикластерной суммы квадратов расстояний (WCSS) */
double calculate_wcss(Point points[], int n, Centroid centroids[]) {
    double wcss = 0.0;
    for (int i = 0; i < n; i++) {
        int c = points[i].cluster;
        double dx = points[i].x - centroids[c].x;
        double dy = points[i].y - centroids[c].y;
        wcss += dx * dx + dy * dy;
    }
    return wcss;
}

int main(void) {
    int n, k;
    Point points[MAX_POINTS];
    Centroid centroids[MAX_CLUSTERS];

    printf("=== Программа кластеризации методом k-средних (k-means) ===\n\n");
    printf("Введите количество точек (от 1 до %d): ", MAX_POINTS);
    if (scanf("%d", &n) != 1 || n < 1 || n > MAX_POINTS) {
        printf("Ошибка: некорректное количество точек.\n");
        return 1;
    }

    printf("Введите координаты X и Y для каждой точки (через пробел):\n");
    for (int i = 0; i < n; i++) {
        printf("Точка %d: ", i + 1);
        if (scanf("%lf %lf", &points[i].x, &points[i].y) != 2) {
            printf("Ошибка: некорректный ввод координат.\n");
            return 1;
        }
        points[i].cluster = -1;
    }

    printf("\nВведите количество кластеров K (от 1 до %d): ", MAX_CLUSTERS);
    if (scanf("%d", &k) != 1 || k < 1 || k > MAX_CLUSTERS) {
        printf("Ошибка: некорректное количество кластеров.\n");
        return 1;
    }
    if (k > n) {
        printf("Ошибка: K (%d) не может превышать N (%d).\n", k, n);
        return 1;
    }

    int iterations = k_means(points, n, centroids, k);
    double wcss = calculate_wcss(points, n, centroids);

    printf("\n=== Результаты кластеризации ===\n");
    printf("Выполнено итераций: %d | WCSS: %.4f\n\n", iterations, wcss);
    printf("| № точки | Координата X | Координата Y | Кластер |\n");
    printf("--------------------------------------------------\n");
    for (int i = 0; i < n; i++) {
        printf("| %7d | %12.2f | %12.2f | %7d |\n",
               i + 1, points[i].x, points[i].y, points[i].cluster + 1);
    }
    printf("\nИтоговые центры кластеров:\n");
    for (int j = 0; j < k; j++) {
        printf("Кластер %d: (%.2f; %.2f)\n", j + 1, centroids[j].x, centroids[j].y);
    }
    return 0;
}
