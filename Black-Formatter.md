Black violates the principles that continuations must be indented

This causes severe readability issues.

Example 1:

	reward_metric=[
        RewMetricControlsDistance(
            control_weights={CtrlKey.focus: 1.0}, rewarded_control_keys=[CtrlKey.focus]
        ).with_weight(0.1),
        RewMetricHistogram(
            bins=10, histogram_distance=distribution_intersection, image_processor=lpc_map
        ).with_weight(10.0),
        RewMetricHistogramMsvDifference().with_weight(0.3),
    ],

Because black does not indent continuations, parsing is rendered more difficult.
It is not as clear that the above is a list of three items.
Better:

	reward_metric=[
        RewMetricControlsDistance(
	            control_weights={CtrlKey.focus: 1.0}, rewarded_control_keys=[CtrlKey.focus]
	        ).with_weight(0.1),
        RewMetricHistogram(
	            bins=10, histogram_distance=distribution_intersection, image_processor=lpc_map
	        ).with_weight(10.0),
        RewMetricHistogramMsvDifference().with_weight(0.3),
    ],


Example 2:

    reward_metric = RewMetricControlsDistance(
		overridden_control_ranges=overridden_control_ranges
    ).create_reward_metric()

This is hard to parse, because it the continuation is at the same level as the original assignment, so it looks like there is more than one statement.
Better:

    reward_metric = RewMetricControlsDistance(
			overridden_control_ranges=overridden_control_ranges
	    ).create_reward_metric()


Example 3:

PPOParams(
	discount_factor=gamma,
	gae_lambda=gae_lambda,
	action_bound_method=bound_action_method,
	reward_normalization=rew_norm,
	ent_coef=ent_coef,
	vf_coef=vf_coef,
	max_grad_norm=max_grad_norm,
	value_clip=value_clip,
	advantage_normalization=norm_adv,
	eps_clip=eps_clip,
	dual_clip=dual_clip,
	recompute_advantage=recompute_adv,
	lr=lr,
	lr_scheduler_factory=LRSchedulerFactoryLinear(sampling_config)
	if lr_decay
	else None,
	dist_fn=DistributionFunctionFactoryIndependentGaussians(),
),

It is impossible to parse this: The continuation is easily overlooked.


Example 4:

Utterly unreadable:


    for key, value in non_perceptual_metrics.items():
        additional_callbacks_to_collect[
            f"{get_df_column_name(key, OutputType.prediction.value, VariableType.regression.value)}"
        ] = lambda env, model=value: model.predict(
            pd.DataFrame({RefFreeFeature.image.value: [env.current_image]})
        ).values.item()

Better:

   for key, value in non_perceptual_metrics.items():
        additional_callbacks_to_collect[f"{get_df_column_name(key, OutputType.prediction.value, VariableType.regression.value)}"] = \
            lambda env, model=value: \
	           model.predict(pd.DataFrame({RefFreeFeature.image.value: [env.current_image]}) \
                   .values.item()


Example function:


def _create_worst_rejected_best_accepted_plot(
        self, episode_collection: EpisodeCollection[MetaAgentEpisode]
    ) -> plt.Figure:
        def dists_key(e: Episode):
            return e.dists_target_final

        accepted_episodes, rejected_episodes = self._accepted_rejected_episodes(episode_collection)
        worst_accepted_episodes = sorted(accepted_episodes, key=dists_key, reverse=True)[
            : self.num_best_worst
        ]
        best_rejected_episodes = sorted(rejected_episodes, key=dists_key, reverse=False)[
            : self.num_best_worst
        ]

        def title(i: int, episode: MetaAgentEpisode, attribute_str):
            lines = [
                f"#{i} {attribute_str} image (according to DISTS)",
                f"DISTS = {episode.dists_target_final:.3f}",
            ]
            for item in episode.iqm_termination_data.items:
                lines.append(
                    f"{item.iqm_term_crit_meta.name}={item.iqm_value:.3f} "
                    + f"(thresh={item.iqm_term_crit_meta.threshold:.3f})"
                )
            return "\n".join(lines)

        titles = [
            title(i, e, "WORST ACCEPTED") for i, e in enumerate(worst_accepted_episodes, start=1)
        ]
        titles += [
            title(i, e, "BEST REJECTED") for i, e in enumerate(best_rejected_episodes, start=1)
        ]
        fig = FinalVsTargetPatchComparisonPlot(
            worst_accepted_episodes + best_rejected_episodes, titles
        ).create_figure()
        return fig

before:

def _create_worst_rejected_best_accepted_plot(self, episode_collection: EpisodeCollection[MetaAgentEpisode]) -> plt.Figure:
	def dists_key(e: Episode):
		return e.dists_target_final

	accepted_episodes, rejected_episodes = self._accepted_rejected_episodes(episode_collection)
	worst_accepted_episodes = sorted(accepted_episodes, key=dists_key, reverse=True)[:self.num_best_worst]
	best_rejected_episodes = sorted(rejected_episodes, key=dists_key, reverse=False)[:self.num_best_worst]

	def title(i: int, episode: MetaAgentEpisode, attribute_str):
		lines = [
			f"#{i} {attribute_str} image (according to DISTS)",
			f"DISTS = {episode.dists_target_final:.3f}",
		]
		for item in episode.iqm_termination_data.items:
			lines.append(f"{item.iqm_term_crit_meta.name}={item.iqm_value:.3f} " +
						 f"(thresh={item.iqm_term_crit_meta.threshold:.3f})")
		return "\n".join(lines)

	titles = [title(i, e, "WORST ACCEPTED") for i, e in enumerate(worst_accepted_episodes, start=1)]
	titles += [title(i, e, "BEST REJECTED") for i, e in enumerate(best_rejected_episodes, start=1)]
	fig = FinalVsTargetPatchComparisonPlot(worst_accepted_episodes + best_rejected_episodes, titles).create_figure()
	return fig



Unreadable signature:

```python
def create_variations_sequentially(
        self,
        variation_scope: VariationInstructionSnippet
        | str = VariationInstructionSnippet.SPECIFIC_COLORS_SHAPES,
        variation_description_sequence: VariationDescriptionSequence
        | Sequence[str] = VariationDescriptionSequence.UI_ELEMENT_STATES,
    ) -> SVGVariations:
```

better:

```python
def create_variations_sequentially(
        self,
        variation_scope: VariationInstructionSnippet
            | str = VariationInstructionSnippet.SPECIFIC_COLORS_SHAPES,
        variation_description_sequence: VariationDescriptionSequence
            | Sequence[str] = VariationDescriptionSequence.UI_ELEMENT_STATES,
    ) -> SVGVariations:
```