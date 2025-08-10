# Análise de Evasão de Clientes (Churn)

1. Introdução
O objetivo desta análise é compreender os fatores que influenciam a evasão de clientes (churn) em uma empresa de serviços. A evasão impacta diretamente na receita e crescimento do negócio. Entender os motivos e perfis de clientes que cancelam ajuda a criar estratégias eficazes de retenção.

df_expanded.head()


2. Limpeza e Tratamento de Dados
Verificação e correção de valores ausentes e duplicados.
Conversão de tipos, especialmente Charges.Total para float.
Padronização de variáveis categóricas.
Tratamento dos dados faltantes em colunas como MultipleLines.
keyboard_arrow_down
3. Análise Exploratória de Dados
Distribuição da Evasão (Churn)
Visualizamos a proporção de clientes que permaneceram e os que cancelaram.

churn_counts = df_expanded['Churn'].value_counts()
colors = ['#4CAF50', '#F44336']
labels = ['Permaneceu (0)', 'Cancelou (1)']

plt.figure(figsize=(6,6))
plt.pie(churn_counts, labels=labels, autopct='%1.1f%%', startangle=90, colors=colors)
plt.title('Distribuição de Clientes por Status de Churn')
plt.show()

Clique duas vezes (ou pressione "Enter") para editar

keyboard_arrow_down
Taxa de Churn por Variáveis Categóricas
Analisamos a taxa de evasão por gênero, tipo de contrato e método de pagamento.

categorical_vars = ['gender', 'Contract', 'PaymentMethod']

plt.figure(figsize=(8, 6 * len(categorical_vars)))

for i, col in enumerate(categorical_vars, 1):
    plt.subplot(len(categorical_vars), 1, i)
    
    churn_rate = df_expanded.groupby(col)['Churn'].mean() * 100
    plot_df = pd.DataFrame({col: churn_rate.index, 'ChurnRate': churn_rate.values})
    n_colors = len(plot_df[col].unique())
    palette = sns.color_palette('Set2', n_colors=n_colors)
    
    ax = sns.barplot(data=plot_df, x=col, y='ChurnRate', hue=col, dodge=False, palette=palette, legend=False)
    plt.title(f'Taxa de Churn por {col}')
    plt.ylabel('Taxa de Churn (%)')
    plt.xlabel(col)
    plt.ylim(0, churn_rate.max() + 10)
    
    for p in ax.patches:
        height = p.get_height()
        ax.annotate(f'{height:.1f}%', (p.get_x() + p.get_width() / 2, height),
                    ha='center', va='bottom', fontsize=10)
    
    plt.xticks(rotation=25)

plt.tight_layout()
plt.show()


keyboard_arrow_down
Análise das Variáveis Numéricas por Status de Churn
Exploramos como tempo de contrato e total gasto se distribuem entre clientes que cancelaram e que permaneceram.

num_vars = ['Charges.Total', 'tenure']

plt.figure(figsize=(12, 6 * len(num_vars)))

for i, col in enumerate(num_vars, 1):
    plt.subplot(len(num_vars), 2, 2*i - 1)
    sns.boxplot(data=df_expanded, x='Churn', y=col, hue='Churn', palette={0:'#4CAF50', 1:'#F44336'}, dodge=False, legend=False)
    plt.title(f'Boxplot de {col} por Churn')
    plt.xlabel('Churn (0 = Não, 1 = Sim)')
    plt.ylabel(col)
    
    plt.subplot(len(num_vars), 2, 2*i)
    sns.violinplot(data=df_expanded, x='Churn', y=col, hue='Churn', palette={0:'#4CAF50', 1:'#F44336'}, dodge=False, legend=False)
    plt.title(f'Violinplot de {col} por Churn')
    plt.xlabel('Churn (0 = Não, 1 = Sim)')
    plt.ylabel(col)

plt.tight_layout()
plt.show()


4. Conclusões e Recomendações
Clientes com contratos mensais têm maior propensão a cancelar.
O tempo de permanência é um fator chave na retenção.
Clientes com menor gasto tendem a cancelar mais.
Métodos de pagamento também influenciam na evasão.
Recomendações:

Criar programas de fidelização para contratos mensais.
Investir em campanhas de retenção no início do contrato.
Revisar métodos de pagamento com maiores taxas de cancelamento.
Personalizar ofertas para clientes com menor gasto.# 
