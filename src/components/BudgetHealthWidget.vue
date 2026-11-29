<template>
    <v-card subtitle="Budget health">
              <v-card-text>
                
                <v-row>
                  <v-col>
                    <div class="text-overline">Budgeted</div>
                    <div>{{
                    formatNumber(grandTotalBudgeted, NumberFormats.Price) }}</div>
                    <v-progress-linear :model-value="budgetedPercent" 
                      :color="budgetedPercent > 100 ? 'error' : 'primary'" height="15" rounded="lg">
                    </v-progress-linear>
                    <div class="text-caption font-italic text-medium-emphasis">{{formatNumber(grandTotalBudgeted - grandTotalSpent, NumberFormats.Price)}} remaining</div>
                  </v-col>
                   <v-col>
                    <div class="text-overline">Forecasted</div>
                    <div>{{
                    formatNumber(grandTotalForecasted, NumberFormats.Price) }}</div>
                    <v-progress-linear :model-value="forecastedPercent"
                      :color="forecastedPercent > 100 ? 'error' : 'primary'" height="15" rounded="lg">
                    </v-progress-linear>
                    <div class="text-caption font-italic text-medium-emphasis">{{formatNumber(grandTotalForecasted - grandTotalSpent, NumberFormats.Price)}} remaining</div>
                  </v-col>
                </v-row>
                <v-row>
                  <v-col>
                    <v-list density="compact">
                      <v-list-item>
                        <v-list-item-subtitle>
                          <div v-if="grandTotalSpent < grandTotalBudgeted && grandTotalForecasted < grandTotalBudgeted">
                            You are on budget and expected to stay on budget
                          </div>
                          <div v-else-if="grandTotalSpent < grandTotalBudgeted && grandTotalForecasted > grandTotalBudgeted">
                            You are on budget currently but expected to go over budget
                          </div>
                          <div v-else>
                            You are over budget
                          </div>
                      
                        </v-list-item-subtitle>
                        <template v-slot:prepend>
                          <v-icon v-if="grandTotalSpent < grandTotalBudgeted && grandTotalForecasted < grandTotalBudgeted" icon="mdi-checkbox-marked-circle-outline" color="success" size="large"></v-icon>
                          <v-icon v-else icon="mdi-alert" :color="grandTotalSpent < grandTotalBudgeted && grandTotalForecasted > grandTotalBudgeted ? 'warning' : 'error'"></v-icon>
                        </template>

                      </v-list-item>
                      <v-divider></v-divider>
                      <v-list-item>
                        <v-list-item-subtitle>
                          <div v-if="unbudgetedAmount > 0">
                            {{ formatNumber(unbudgetedAmount, NumberFormats.Price) }} not budgeted across {{ nonBudgetedCategories.filter(x => x.grandTotal > 0).length  }} categories
                          </div>
                          <div v-else>
                            All spending budgeted for

                          </div>
                      
                        </v-list-item-subtitle>
                        <template v-slot:prepend>
                          <v-icon v-if="unbudgetedAmount > 0" icon="mdi-alert" color="error" size="large"></v-icon>
                          <v-icon v-else icon="mdi-checkbox-marked-circle-outline" color="success"></v-icon>
                        </template>

                      </v-list-item>
                      <v-divider></v-divider>
                      <v-list-item>
                        <v-list-item-subtitle>
                          <div v-if="overBudgetCategories.length > 0">
                            Over budget in {{overBudgetCategories.length }} categories                          
                          </div>
                          <div v-else>
                            Within budget in all categories
                          </div>
                        </v-list-item-subtitle>
                        <template v-slot:prepend>
                          <v-icon v-if="overBudgetCategories.length > 0" icon="mdi-alert" color="error" size="large"></v-icon>
                          <v-icon v-else icon="mdi-checkbox-marked-circle-outline" color="success"></v-icon>
                        </template>
                      </v-list-item>
                      <v-divider></v-divider>
                      <v-list-item>
                        <v-list-item-subtitle>
                          <div v-if="atRiskBudgetCategories.length > 0">
                            {{atRiskBudgetCategories.length }} categories at risk of going over budget                        
                          </div>
                          <div v-else>
                            All budgets estimated to stay within budget
                          </div>
                      
                        </v-list-item-subtitle>
                        <template v-slot:prepend>
                          <v-icon v-if="atRiskBudgetCategories.length > 0" icon="mdi-alert" color="warning" size="large"></v-icon>
                          <v-icon v-else icon="mdi-checkbox-marked-circle-outline" color="success"></v-icon>
                        </template>

                      </v-list-item>
                    </v-list>
                  </v-col>
                  </v-row>
                
                </v-card-text>
                
            </v-card>
</template>
<script lang="ts" setup>
import BudgetModel from '@/data/classes/BudgetModel';
import BudgetService from '@/data/services/BudgetService';
import { formatNumber, NumberFormats } from '@/utilities/NumberFormattingUtility';
import { useCategoryStore } from '@/stores/CategoryStore';
import CategoryTypeEnum from '@/data/enumerations/CategoryType';
import BudgetTypeEnum from '@/data/enumerations/BudgetType';

const budgets = ref<BudgetModel[]>([]);
const nonBudgetedCategories = ref<BudgetModel[]>([]);

const categoryStore = useCategoryStore();

const grandTotalBudgeted = computed(() => budgets.value.reduce((acc, budget) => acc + budget.budgetAmount, 0));
const grandTotalSpent = computed(() => 
    budgets.value.reduce((acc, budget) => acc + budget.grandTotal, 0));
const grandTotalForecasted = computed(() => budgets.value.reduce((acc, budget) => acc + budget.forecasted, 0));
const budgetedPercent = computed(() => grandTotalSpent.value / grandTotalBudgeted.value * 100);
const forecastedPercent = computed(() => grandTotalForecasted.value / grandTotalBudgeted.value * 100);
const overBudgetCategories = computed(() => budgets.value.filter(x => x.remaining < 0));
const atRiskBudgetCategories = computed(() => budgets.value.filter(x => x.grandTotal < x.budgetAmount && x.forecasted > x.budgetAmount));
const unbudgetedAmount = computed(() => nonBudgetedCategories.value.reduce((acc, budget) => acc + budget.grandTotal, 0));

onMounted(async () => {
    budgets.value = (await new BudgetService().getMultiple().then(data => data.map(x => new BudgetModel(x))));
    budgets.value.forEach(async x => await x.setStatistics());
    nonBudgetedCategories.value = categoryStore.categories.filter(x => 
        x.type === CategoryTypeEnum.Expense.value && 
        x.ignore === false &&
        budgets.value.find(y => y.categoryId === x.pk) == null).map(y => {
            const budget = new BudgetModel(
                {
                    categoryId: y.pk!,
                    categoryName: y.name,
                    type: BudgetTypeEnum.Monthly.value,
                    amount: 0,
                    year: 0,
                    manualForecast: false,
                    manualForecastAmount: 0
                }
            );
                        return budget;
        });
    nonBudgetedCategories.value.forEach(async x => await x.setStatistics());
});
</script>